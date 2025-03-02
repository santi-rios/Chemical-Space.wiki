
## Overview

This Shiny application visualizes country contributions to chemical space expansion through multiple interactive perspectives. The app features three main views and sophisticated data filtering capabilities.

## Data Handling

### Initialization
```r
- Loads data from CSV files during startup
- Contains commented Parquet file loading for potential future use
- Pre-processes data with continent reassignments and percentage scaling

## UI Structure

### Header Section
```r
- Centered value box showing top 5 producers based on total contribution percentage
- Navbar with chemistry-themed title linking to source paper
- Responsive theme using Bootswatch "flatly" with custom styling

### Sidebar Controls
```r
1. Year Range Selector (1996-2022)
2. Country Selection:
   - Dynamic updating based on data mode
   - Top 8 countries auto-selected initially
   - Deselect All/Plot Top Countries buttons
3. Data Mode Toggle:
   - Individual Countries vs Collaborations
4. Region Filter (conditional for Individual mode)
5. Summary statistics and flag buttons for quick access

## Core Functionality

### Reactive Data Flow
```r
1. Base Filtering (df() reactive):
   - Filters collab/non-collab data based on mode
   - Applies region filter when applicable
   - Cached for performance

2. Dynamic UI Updates:
   - Region selector updates based on non-collab data
   - Country list dynamically filters based on mode/region
   - Top Countries button calculates top 8 from current subset

3. Data Processing:
   - filtered_data_raw() applies year/country filters
   - Debounced version prevents excessive updates
   - Cached version improves responsiveness

## Visualization Modules

### 1. National Trends Tab

#### Time Series Plot
```r
- Dual display mode (Individual/Collaborations)
- Features:
  - Viridis color scale with custom colors for key countries
  - Auto-labeling of country codes at line endpoints
  - Interactive tooltips with detailed percentages
  - Responsive scaling for different data modes

#### World Map
```r
- Highchart implementation with dual display modes:
  - Individual Countries: Average contribution heatmap
  - Collaborations: Partnership network visualization
- Custom tooltips show best/worst performance years
- Robinson projection for accurate area representation

#### Substance Analysis
```r
- Chemical type selector (Organic/Organometallic/Rare-Earths)
- Parallel coordinates plot showing regional distribution
- Size-encoded points for contribution magnitude

### 2. Cartogram Tab
```r
- Leaflet-based proportional symbol map
- Requires manual reload after filter changes
- NASA night lights base layer option
- Dynamic marker sizing based on average contribution

### 3. Article Figures Tab
```r
- Animated scatter plot replicating paper figures
- Yearly progression visualization
- Size-encoded points with Dark2 color scheme

## Special Features

### Performance Optimizations
```r
- Debounced reactive expressions (300ms delay)
- bindCache() usage for filtered datasets
- Selective data aggregation in map views
- Server-side selectize initialization

### Interactive Elements
```r
- Flag buttons with country-specific modals
- Collaboration network parsing in map tooltips
- Contextual notifications for mode changes
- Persistent selection maintenance across filters

### Custom Styling
```r
- Themed color scales for key nations
- CSS overrides for value boxes and buttons
- Loading spinners with custom color matching
- Institution logos in footer with responsive sizing

## Key Functions

### Top Producer Calculation
```r
- Aggregates percentages across selected years
- Ranks countries by total contribution
- Extracts ISO3C codes of top 5 performers

### Collaboration Processing
```r
- Special handling for hyphen-separated country codes
- Network expansion for partnership visualization
- Cross-filtering in modal dialogs

### Data Transformation Pipeline
```r
1. Raw data filtering
2. Temporal aggregation
3. Geographic metadata joining
4. Percentage normalization
5. Caching for repeated access