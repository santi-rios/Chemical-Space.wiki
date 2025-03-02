
## 1. Overview

The Shiny app is structured into several key components, each serving a specific purpose in data visualization and user interaction:

*   **Top Value Box:** Displays the top producing countries based on the current selection, offering a quick summary.
*   **Navigation Bar:** Provides a multi-tab interface for exploring different facets of the data:
    *   **🗺️National Trends:**  Focuses on national-level trends, including time series plots, geographical maps, and substance type analysis.
    *   **Cartogram🗺️:** Presents a leaflet map with markers representing countries, sized according to their contribution.
    *   **Article Figures:**  Showcases figures extracted from the associated research article for comparison.
*   **Sidebar Filters:**  Offers interactive controls to filter and refine the data displayed in the main panels.
*   **Footer Logos:** Displays logos of contributing institutions.

## 2. User Interface (UI) Logic

The UI is built using `bslib`'s `page_navbar` structure, providing a modern and responsive layout.

### 2.1. Top Value Box

*   A `value_box` is displayed at the top, centered across the page.
*   **Title:** "Top Producers in Selection (Total Value)" - indicating it dynamically shows top producers based on filters.
*   **Value:** `textOutput("top_producer")` - This will be populated by the server with a comma-separated list of top country codes.

### 2.2. Navigation Bar (`page_navbar`)

*   **Title Link:** The navbar title is a link to the ChemRxiv article associated with the app, opening in a new tab (`target = "_blank"`).
*   **Selected Tab:**  Defaults to "🗺️National Trends" when the app starts.
*   **Theme:** `bs_theme(version = 5, bootswatch = "flatly")` - Applies a flatly Bootswatch theme for visual styling.
*   **Sidebar:**
    *   **Title:** "Country and Region Filters 🌍" -  Clearly labels the sidebar's purpose.
    *   **`sliderInput("years", ...)`:**  Allows users to select a year range (1996-2022) to filter the data.
    *   **`fluidRow(...)`:**  Arranges two action buttons in a row:
        *   **"Deselect All" (deselectAll):**  Clears all selected countries in the country selection input.
        *   **"Plot Top Countries" (plotTopCountries):**  Automatically selects the top contributing countries based on current filters.
    *   **`selectizeInput("countries", ...)`:**  A searchable dropdown menu for selecting countries.
        *   `choices = NULL` - Initially empty, populated dynamically by the server.
        *   `multiple = TRUE` - Allows selection of multiple countries.
        *   `options = list(plugins = "remove_button", maxItems = 10)` -  Uses "remove\_button" plugin for easy deselection and limits selection to a maximum of 10 countries for clarity.
    *   **`tooltip(...)`:** Provides an information tooltip explaining the country selection feature.
    *   **`radioButtons("data_mode", ...)`:**  Allows users to switch between "Individual Countries" and "Collaborations" data modes.
    *   **`conditionalPanel(...)`:**  Displays a region filter (`selectizeInput("region", ...)`) only when "Individual Countries" data mode is selected.
        *   `choices = "All"` -  Initially set to "All", dynamically updated in the server.
    *   **`uiOutput("summaryText")`:**  Dynamically displays a summary of the currently filtered data (number of observations, selected year range).
    *   **`uiOutput("flagButtons")`:**  Dynamically generates buttons with country flags for quick country information access.

### 2.3. Navigation Panels (`nav_panel`)

*   **"🗺️National Trends"**:
    *   **`card(...)`**:  Encapsulates content within a card layout.
    *   **`navset_card_tab(...)`**: Creates tabbed panels within the card.
        *   **"Trends📈"**: `withSpinner(plotlyOutput("trendPlot", height = 600), ...)` - Displays an interactive time series plot (`trendPlot`) showing trends over years, with a loading spinner.
        *   **"Map📌"**: `uiOutput("mapPlot")` -  Dynamically renders either `highchartOutput("geoPlot", ...)` for Individual Countries or `highchartOutput("collabMap", ...)` for Collaborations, each displaying a geographical map, with a loading spinner.
        *   **"Substance Types🧪"**:
            *   `fluidRow(column(4, selectInput("chemicalSelector", ...)))` -  A dropdown (`chemicalSelector`) to select chemical type (Organic, Organometallic, Rare-Earths).
            *   `withSpinner(plotlyOutput("substancePlot", height = 600), ...)` - Displays an interactive plot (`substancePlot`) showing trends by chemical type, with a loading spinner.

*   **"Cartogram🗺️"**:
    *   `conditionalPanel(condition = "input.data_mode == 'Individual Countries'", ...)` -  This panel is only visible when "Individual Countries" data mode is selected, as cartograms are relevant to individual countries.
    *   `tooltip(...)` -  Provides a tooltip explaining the Cartogram limitations and usage.
    *   `actionButton("map2_reload", "Reload Map", ...)` - A button to manually reload the cartogram map, as it might not update automatically with filters for performance reasons.
    *   `leafletOutput("geoPlot2", height = 600)` -  Displays a Leaflet map (`geoPlot2`) for the cartogram.

*   **"Article Figures"**:
    *   `fluidRow(column(4, selectInput("article_source", ...)))` -  A dropdown (`article_source`) to select the source of article figures to display.
    *   `withSpinner(plotlyOutput("articlePlot", height = 600), ...)` - Displays an interactive plot (`articlePlot`) showing figures from the selected article source, with a loading spinner.

### 2.4. Footer Logos

*   A `div` containing `img` tags to display logos of different institutions at the bottom of the page.

## 3. Server-Side Logic (Server)

The `server` function contains the reactive logic that powers the app.

### 3.1. Reactive Data Filtering (`df <- reactive(...)`)

*   `df <- reactive(...)` -  Creates a reactive expression named `df` that returns the base dataset filtered based on the selected `data_mode` and `region`.
    *   It starts by filtering `df_global` to either `is_collab == FALSE` (Individual Countries) or `is_collab == TRUE` (Collaborations).
    *   If "Individual Countries" mode and a region other than "All" is selected, it further filters by `region`.
    *   This reactive expression is the foundation for all subsequent data filtering and plotting.

### 3.2. Dynamic Region Choices (`observe(...)`)

*   `observe(...)` -  Observes changes in `input$data_mode`.
*   `req(input$data_mode == "Individual Countries")` -  Ensures this logic only runs when "Individual Countries" mode is active.
*   It dynamically updates the `selectizeInput("region", ...)` choices:
    *   Filters `df_global` to `is_collab == FALSE` to get regions for individual countries.
    *   Extracts unique regions and sorts them.
    *   Preserves the current region selection if it's still valid, otherwise defaults to "All".
    *   `updateSelectizeInput(...)` -  Updates the region selectize input with the new choices.

### 3.3. Dynamic Country Choices (`observe(...)` and `observeEvent(input$plotTopCountries, ...)`)

*   **`observe(...)`**:
    *   `req(df())` -  Ensures this logic runs only when the reactive `df()` expression is valid (data is loaded and filtered initially).
    *   Dynamically updates the `selectizeInput("countries", ...)` choices based on the currently filtered data `df()`:
        *   Extracts unique countries from `df()`.
        *   Keeps the intersection of previously selected countries with the valid countries (to maintain selections across filters).
        *   If no countries are selected, it picks the top 8 countries based on the sum of percentages in the current `df()`.
        *   `updateSelectizeInput(...)` - Updates the country selectize input with new choices and selections.

*   **`observeEvent(input$plotTopCountries, ...)`**:
    *   Reacts to clicks on the "Plot Top Countries" button.
    *   Similar to the `observe` block above, it calculates the top 8 countries based on the current `df()` data.
    *   `updateSelectizeInput(session, "countries", selected = new_selection)` - Updates the country selection input with these top countries.

### 3.4. Data Filtering Based on User Inputs (`filtered_data_raw`, `filtered_data_debounced`, `filtered_data`)

*   **`filtered_data_raw <- reactive(...)`**:
    *   Filters the reactive `df()` data based on the selected year range (`input$years`) and selected countries (`input$countries`).
    *   This is the raw, unfiltered reactive data based on the user inputs.

*   **`filtered_data_debounced <- filtered_data_raw %>% debounce(300)`**:
    *   Applies `debounce(300)` to `filtered_data_raw`. This means that the `filtered_data_debounced` reactive expression will only update 300 milliseconds after the last change in `filtered_data_raw`. This is used to improve performance by preventing plots from re-rendering on every small input change (e.g., dragging a slider).

*   **`filtered_data <- reactive(...) %>% bindCache(...)`**:
    *   `filtered_data_raw()` -  Uses the immediately updated data (not debounced) for faster responsiveness in some parts of the app (like the value box).
    *   `bindCache(input$years, input$countries, input$data_mode, input$region)` - Implements caching for this reactive expression.  If the inputs (`input$years`, `input$countries`, `input$data_mode`, `input$region`) haven't changed since the last calculation, the cached result is used, further improving performance.

### 3.5. "Deselect All" Button (`observeEvent(input$deselectAll, ...)`)

*   `observeEvent(input$deselectAll, ...)` -  Reacts to clicks on the "Deselect All" button.
*   `updateSelectizeInput(session, "countries", selected = character(0))` - Clears the selected countries in the `selectizeInput("countries", ...)` by setting `selected` to an empty character vector.

### 3.6. Plot Renderings (`renderPlotly`, `renderHighchart`, `renderLeaflet`)

*   **`output$trendPlot <- renderPlotly(...)`**:
    *   Renders the time series trend plot in the "Trends📈" tab.
    *   `req(nrow(filtered_data()) > 0)` - Ensures plot is rendered only if there's data after filtering.
    *   Filters `filtered_data()` to `chemical == "All"`.
    *   Uses `ggplot2` to create a line plot of `percentage` over `year`, grouped by `country`.
    *   Adds interactive tooltips using `plotly`.
    *   Customizes plot aesthetics (colors, labels, theme) and uses different titles based on `input$data_mode`.
    *   Converts `ggplot2` plot to interactive `plotly` plot using `ggplotly()`.

*   **`output$mapPlot <- renderUI(...)`**:
    *   Dynamically renders either a `highchartOutput` for individual countries or collaborations based on `input$data_mode`.

*   **`output$geoPlot <- renderHighchart(...)`**:
    *   Renders a Highcharts world map in the "Map📌" tab when "Individual Countries" is selected.
    *   `req(nrow(filtered_data()) > 0, input$data_mode == "Individual Countries")` - Conditions for rendering.
    *   Aggregates `filtered_data()` to calculate the average percentage contribution (`value`) for each country (iso3c) across the selected years, along with best and worst years.
    *   Uses `hcmap("custom/world-robinson-lowres", ...)` to create a Highcharts map.
    *   Sets data, join column (`iso-a3` to `iso3c`), value column (`value`), and name for tooltip.
    *   Customizes color axis (`hc_colorAxis`), legend (`hc_legend`), tooltip (`hc_tooltip`), map navigation (`hc_mapNavigation`), and titles (`hc_title`, `hc_subtitle`).

*   **`output$collabMap <- renderHighchart(...)`**:
    *   Renders a Highcharts world map in the "Map📌" tab when "Collaborations" is selected.
    *   More complex logic to handle collaboration data (which is represented as country pairs in `iso3c_combo`).
    *   Processes `filtered_data()` to calculate average collaboration contribution, best/worst years for collaborations.
    *   Expands collaboration pairs into individual countries for map display.
    *   Uses `hcmap(...)` similar to `geoPlot`, but with adjusted tooltips and titles to reflect collaboration data.

*   **`output$geoPlot2 <- renderLeaflet(...)`**:
    *   Initializes a Leaflet map in the "Cartogram🗺️" tab.
    *   Sets provider tiles (NASA night view and CartoDB Positron).
    *   Sets initial view and zoom level.

*   **`observeEvent(input$map2_reload, ...)`**:
    *   Reacts to clicks on the "Reload Map" button in the Cartogram tab.
    *   `req(nrow(filtered_data()) > 0, input$data_mode == "Individual Countries")` - Conditions for updating the cartogram.
    *   Aggregates `filtered_data()` to calculate the average percentage for each country, including latitude and longitude.
    *   Uses `leafletProxy("geoPlot2", data = data)` to update the existing Leaflet map.
    *   Clears existing markers and adds `addCircleMarkers` based on the aggregated data, with radius scaled to `value` and color based on a "Reds" color palette.
    *   Adds layer control for base layers and markers.

*   **`output$substancePlot <- renderPlotly(...)`**:
    *   Renders the substance type plot in the "Substance Types🧪" tab.
    *   `req(nrow(filtered_data()) > 0)` - Ensures plot is rendered only with data.
    *   Filters `filtered_data()` based on the selected `input$chemicalSelector`.
    *   Uses `ggplot2` to create a line plot of `percentage` over `year`, grouped by `country`, filled by `region`, and shaped by `chemical`.
    *   Adds interactive tooltips using `plotly`.
    *   Customizes plot aesthetics, labels, theme, and color palette (similar color palette to `trendPlot`).
    *   Converts `ggplot2` plot to interactive `plotly` plot using `ggplotly()`.

### 3.7. Value Box and Summary Text (`renderText`, `renderUI`)

*   **`output$top_producer <- renderText(...)`**:
    *   Renders the text for the top value box.
    *   `req(filtered_data())` - Ensures calculation only happens when there's filtered data.
    *   Aggregates `filtered_data()` to sum `percentage` for each country (`iso3c`).
    *   Selects the top 5 countries using `slice_max(total, n = 5)`.
    *   Pulls the `iso3c` codes of the top countries and pastes them into a comma-separated string for display.

*   **`output$summaryText <- renderUI(...)`**:
    *   Renders dynamic summary text below the filters.
    *   Checks if `filtered_data()` has rows. If not, displays "No data for this selection.".
    *   If data exists, generates HTML using `glue` to display the number of observations and the selected year range.
    *   Includes a prompt to click on flag buttons for more information.

### 3.8. Flag Buttons and Modal (`renderUI`, `observeEvent`)

*   **`output$flagButtons <- renderUI(...)`**:
    *   Renders the flag buttons dynamically.
    *   `req(filtered_data())` - Ensures buttons are rendered only with filtered data.
    *   Determines unique country codes (`iso2c` for individual countries, or extracts from `iso3c` for collaborations) from `filtered_data()`.
    *   If there are country codes, it creates a list of `tags$button` for each code:
        *   Each button has `class = "btn btn-outline-secondary btn-sm"`.
        *   `onclick` JavaScript code is added to each button to set a Shiny input value `selectedCountry` when clicked.
        *   Each button contains a `tags$img` tag to display the country flag using `flagcdn.com` URL.
        *   Country code text is also added to the button.
    *   Uses `do.call(tags$div, btns)` to render all buttons within a `div`.

*   **`observeEvent(input$selectedCountry, ...)`**:
    *   Reacts to changes in `input$selectedCountry` (triggered by clicking flag buttons).
    *   `req(filtered_data())` - Ensures modal logic only runs when there's filtered data.
    *   `sel_iso <- input$selectedCountry` - Gets the selected country code from the input.
    *   Filters `filtered_data()` to get data for the selected country (based on `iso2c` or `grepl(sel_iso, iso3c)` for collaborations).
    *   If no data is found for the selected country, returns early.
    *   Calculates `max_value`, `min_value`, and `collab_countries` (for collaboration mode) for the selected country.
    *   Creates `content` (tagList) for the modal dialog, including country information (max/min percentages, collaborations).
    *   Uses `showModal(modalDialog(...))` to display a modal dialog with country details when a flag button is clicked.

### 3.9. Article Figures Plot (`output$articlePlot <- renderPlotly(...)`)

*   **`output$articlePlot <- renderPlotly(...)`**:
    *   Renders the article figures plot in the "Article Figures" tab.
    *   `req(input$article_source)` - Ensures plot is rendered when an article source is selected.
    *   Subsets `figure_article` based on `input$article_source`.
    *   Uses `plotly` directly (`plot_ly`) to create a scatter plot with animation.
    *   Sets `x`, `y`, `type = 'scatter'`, `mode = 'markers'`, `color`, `colors`, `alpha`, `size`, `marker`, `text`, and `frame` properties for the `plotly` plot to create an animated bubble chart.
    *   Sets layout (`layout`) properties for title and axis labels.
    *   Sets animation options (`animation_opts`) for frame duration, transition, and redraw behavior.

### 3.10. Notifications (`observe(...)`)

*   Two `observe(...)` blocks are used to display notifications:
    *   For "Individual Countries" mode:  Warns that Cartogram requires manual reload and other plots refresh automatically.
    *   For "Collaborations" mode: Warns that Cartogram is not available for collaboration data.
    *   `showNotification(...)` - Displays a Shiny notification message of type "warning".

## 4. Summary of App Logic

In essence, the Shiny app provides an interactive interface to explore country-level and collaboration-level contributions to the chemical space over time. Users can:

*   **Filter data** by year range, countries, region (for individual countries), and data mode (individual countries vs. collaborations).
*   **Visualize trends** using interactive line plots, geographical heatmaps, and cartograms.
*   **Explore substance types** with plots specific to organic, organometallic, and rare-earth substances.
*   **Compare with article figures** for validation and further context.
*   **Quickly identify top producers** and access country-specific information through value boxes and flag buttons with modals.

The app leverages reactive programming in Shiny to dynamically update visualizations and summaries based on user inputs, providing a fluid and informative data exploration experience. The use of caching and debouncing techniques further enhances performance and responsiveness.