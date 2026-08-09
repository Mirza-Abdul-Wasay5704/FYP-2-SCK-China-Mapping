# 🛠️ Sponge City Karachi - Complete Technology Stack & Techniques

## 📋 Table of Contents
1. [Backend Technologies](#backend-technologies)
2. [Frontend Technologies](#frontend-technologies)
3. [AI/ML & Data Science](#aiml--data-science)
4. [Geospatial & Mapping](#geospatial--mapping)
5. [Data Processing & Analysis](#data-processing--analysis)
6. [APIs & External Services](#apis--external-services)
7. [Development & Build Tools](#development--build-tools)
8. [Architecture & Design Patterns](#architecture--design-patterns)
9. [Data Formats & Storage](#data-formats--storage)

---

## Backend Technologies

### Core Framework
| Technology | Version | Purpose |
|---|---|---|
| **Flask** | ≥3.0 | Lightweight Python web framework for REST API |
| **Flask-CORS** | ≥4.0 | Cross-Origin Resource Sharing middleware |
| **Python** | 3.9–3.12 | Programming language for backend logic |

### Key Libraries
| Technology | Version | Purpose |
|---|---|---|
| **Rasterio** | ≥1.3 | Read/write GeoTIFF rasters; coordinate transformations |
| **NumPy** | ≥1.24 | Numerical computing; array operations |
| **Pillow** | ≥10.0 | Image processing (JPEG, PNG, RGBA compositing) |
| **Requests** | ≥2.31 | HTTP client for API calls |
| **Pandas** | ≥2.0 | Data frame manipulation; CSV parsing |
| **Folium** | ≥0.15 | Interactive map generation (legacy component) |
| **OpenPyXL** | ≥3.1 | Excel file handling |
| **python-dotenv** | Latest | Environment variable management (.env files) |

### Core Techniques

#### 1. **Geospatial Analysis**
- **Topographic Wetness Index (TWI) Computation**: `TWI = ln(a / tan(β))`
- **GeoTIFF Parsing**: Reading elevation/TWI raster data using Rasterio
- **Coordinate Transformations**: Pixel-to-lat/lon conversions using rasterio.transform
- **Haversine Distance Calculation**: Precise geographic distance measurements (km)
- **Web Mercator Tile System**: Lat/lon to tile coordinate conversions for satellite tile stitching

#### 2. **Image Processing Pipeline**
- **Satellite Tile Stitching**: Fetches 3×3 grid of 256×256px ESRI tiles → stitches → crops to 640×640
- **RGBA Compositing**: Overlay transparent LULC segmentation masks on satellite imagery
- **Multi-format Encoding**: JPEG compression with quality control (quality=90)
- **Drawing Operations**: ImageDraw for bounding boxes and polygon annotations

#### 3. **Data Processing**
- **GeoTIFF Raster Operations**: Masking nodata values, calculating statistics (min/max/mean/median/std)
- **Greedy Algorithm**: Patch-based hotspot selection with distance constraints
- **Grid Partitioning**: Recursive spatial decomposition into configurable patches

#### 4. **Caching Strategy**
- **File-based Cache**: Satellite tiles and detection results cached to disk
- **Hash-based Keys**: `f"{lat:.6f}_{lon:.6f}_z{zoom}.jpg"` for unique identification
- **JSON Cache**: `smart_insights.json` for AI-generated recommendations
- **Cache Invalidation**: `/api/clear-cache` endpoint for manual flushing

#### 5. **API Key Rotation**
- **Multi-key Management**: Rotating Gemini API keys to prevent quota exhaustion
- **Environment Variables**: Secure credential storage (.env)

---

## Frontend Technologies

### UI Framework & Libraries
| Technology | Version | Purpose |
|---|---|---|
| **React** | 19.2.0 | Component-based UI library |
| **React DOM** | 19.2.0 | DOM rendering for React |
| **Vite** | 7.2.4 | Modern frontend build tool (ESM-based) |

### Mapping & Geospatial
| Technology | Version | Purpose |
|---|---|---|
| **Leaflet** | 1.9.4 | Interactive mapping library |
| **React-Leaflet** | 5.0.0 | React wrapper for Leaflet |
| **Shpjs** | 6.2.0 | Shapefile (SHP) parser for browser |
| **GeoTIFF** | 2.1.4-beta.1 | GeoTIFF reader for browser |

### Data Visualization
| Technology | Version | Purpose |
|---|---|---|
| **Recharts** | 3.8.1 | React charting library (climate stats, histograms) |

### UI & Styling
| Technology | Version | Purpose |
|---|---|---|
| **Tailwind CSS** | 4.1.17 | Utility-first CSS framework |
| **PostCSS** | 8.5.6 | CSS transformation (via Tailwind) |
| **Autoprefixer** | 10.4.22 | Cross-browser CSS prefix injection |
| **Lucide React** | 1.8.0 | Icon library (SVG icons) |

### Development Tools
| Technology | Version | Purpose |
|---|---|---|
| **@vitejs/plugin-react** | 5.1.1 | Vite plugin for React Fast Refresh |
| **ESLint** | 9.39.1 | Code quality & linting |
| **@tailwindcss/postcss** | 4.1.17 | PostCSS support for Tailwind |
| **ESLint Plugins**: react-hooks, react-refresh | Latest | React-specific linting rules |

### Frontend Techniques

#### 1. **Component Architecture**
- **Modular Components**: Dashboard, MapViewer, Sidebar, AnalysisDashboard, etc.
- **State Management**: React hooks (useState) for component-level state
- **Conditional Rendering**: Route-based UI switching (Landing → Dashboard)

#### 2. **Map Visualization**
- **Leaflet Integration**: TileLayer, GeoJSON overlays, polygon rendering
- **Dynamic Layers**: Shapefile visualization (landuse, roads, water, POIs)
- **Spatial Overlays**: TWI hotspots, detection bounding boxes, LULC segmentation masks
- **Color Coding**: LULC legend (road=purple, water=blue, vegetation=green, etc.)

#### 3. **Interactive Dashboards**
- **Responsive Grid Layout**: 25-year climate data visualized in Recharts
- **Real-time Chart Rendering**: Monthly/yearly rainfall, temperature trends
- **Glassmorphism Design**: AI consultant floating panel for weather queries

#### 4. **Streaming & Server-Sent Events (SSE)**
- **Smart Insights Stream**: Markdown recommendations from Gemini streamed to frontend
- **Real-time Rendering**: Progressive UI updates as AI response arrives

#### 5. **Styling Techniques**
- **Utility-first CSS**: Tailwind classes for responsive design
- **Dark Mode Support**: Configurable theme switching
- **Custom CSS**: Global styles for app-specific layouts
- **PostCSS Pipeline**: Autoprefixing, optimization

#### 6. **Asset Management**
- **Vite Asset Inclusion**: Shapefile components (.shp, .dbf, .shx, .prj, .cpg, .tif)
- **CORS Proxy Configuration**: `/api/*` routes proxied to Flask backend
- **Public Assets**: Static layers in `/public/Layers/`

---

## AI/ML & Data Science

### LLM Integration
| Technology | Purpose | Method |
|---|---|---|
| **Google Gemini 2.5 Flash** | AI-powered green infrastructure recommendations | REST API via google-genai SDK |

### Computer Vision Models
| Technology | Version | Purpose |
|---|---|---|
| **YOLOv8** | ≥8.0 | Building/object detection (custom trained) |
| **Roboflow** | Latest | Land Use/Land Cover (LULC) segmentation |

### ML Techniques
| Technique | Application |
|---|---|
| **Object Detection** | Building bounding box identification (mAP 0.92) |
| **Image Segmentation** | Pixel-level LULC classification (F1 0.89) |
| **Inference Optimization** | Model caching, batch processing |
| **Confidence Thresholding** | conf=0.03 for YOLO, custom IOU thresholds |

### Gemini Integration
- **System Prompt Engineering**: Domain-restricted assistant (Karachi climate expert only)
- **Multi-key Rotation**: Load balancing across API keys
- **Streaming Output**: SSE-based real-time markdown generation
- **Prompt Injection Prevention**: Strict rule enforcement in system instruction

### Custom Models
- **YOLOv8 Fine-tuning**: `models/best.pt` trained on Karachi building data
- **Model Persistence**: Cached detection results to avoid re-computation

---

## Geospatial & Mapping

### Data Formats
| Format | Use Case | Tool |
|---|---|---|
| **GeoTIFF (.tif)** | TWI/DEM raster data | Rasterio |
| **Shapefile (.shp/.dbf/.shx)** | Vector layers (roads, water, landuse) | Shpjs, React-Leaflet |
| **GeoJSON** | Dynamic geospatial features | Leaflet |
| **Web Mercator** | Tile-based satellite imagery | ESRI REST API |

### Geospatial Algorithms
| Algorithm | Purpose |
|---|---|
| **TWI Calculation** | Identify flood-prone areas based on topography |
| **Haversine Formula** | Accurate geographic distance measurement |
| **Web Mercator Projection** | Lat/lon ↔ tile coordinate conversion |
| **Rasterization** | Convert vector polygons to pixel grids |
| **Spatial Indexing** | Efficient patch-based analysis |

### External Geospatial Services
| Service | Provider | Purpose |
|---|---|---|
| **World Imagery (0.6m resolution)** | ESRI ArcGIS | High-resolution satellite imagery |
| **OpenStreetMap Tiles** | OSM | Base map layer (optional) |
| **Reverse Geocoding** | Geoapify | Lat/lon → address lookup |

---

## Data Processing & Analysis

### Data Types & Structures
| Data Type | Source | Format |
|---|---|---|
| **Historical Climate** | Weather APIs | 25-year CSV (2000-2025) |
| **Soil Classification** | FAO WRB Database | JSON key-value (28 soil types) |
| **TWI Raster** | DEM Derivatives | GeoTIFF (30m×30m cells) |
| **Detection Results** | YOLO/Roboflow | JSON with coordinates & confidence |
| **AI Recommendations** | Gemini LLM | Markdown text |

### Data Analysis Techniques
| Technique | Implementation |
|---|---|
| **Statistical Summaries** | Mean, median, std, min, max of TWI |
| **Time-Series Analysis** | Monthly/yearly rainfall trends |
| **Percentile Calculation** | Historical rainfall return periods |
| **Area Calculation** | Pixel counting for LULC coverage |
| **Density Estimation** | Building count → urban pressure metrics |

### Data Caching Strategies
- **Satellite Tiles**: File system cache with lat/lon/zoom key
- **Detection Results**: JSON files in `detect_cache/`
- **Smart Insights**: Single `smart_insights.json` for LLM outputs
- **TTL Management**: Manual cache clearing via API endpoint

---

## APIs & External Services

### REST APIs Used
| API | Provider | Endpoint | Method |
|---|---|---|---|
| **Gemini 2.5 Flash** | Google | `api.google.com/genai` | POST (streaming) |
| **ArcGIS World Imagery** | ESRI | `/ArcGIS/rest/services/World_Imagery/MapServer/tile` | GET |
| **Roboflow Inference** | Roboflow | `serverless.roboflow.com/run_workflow` | POST |
| **Geoapify Geocoding** | Geoapify | `/api/geocode/reverse` | GET (unused currently) |

### Authentication Methods
| Service | Auth Type | Storage |
|---|---|---|
| **Gemini** | API Key (rotated) | `.env` (multiple keys) |
| **Roboflow** | API Key | `.env` + hardcoded (legacy) |
| **Geoapify** | API Key | `.env` |

### API Response Handling
- **Streaming Responses**: SSE for Gemini insights
- **Image Binary Streams**: JPEG from ESRI tile API
- **JSON Parsing**: Nested prediction structures from Roboflow
- **Error Recovery**: Graceful fallbacks when services unavailable

---

## Development & Build Tools

### Build System
| Tool | Purpose |
|---|---|
| **Vite** | Fast ESM-based development server & production bundler |
| **npm** | Package manager & script runner |

### Build Scripts
```json
{
  "dev": "vite",                    // Development server (hot reload)
  "build": "vite build",            // Production bundle
  "lint": "eslint .",               // Code quality checking
  "preview": "vite preview"         // Preview production build
}
```

### Code Quality
| Tool | Purpose |
|---|---|
| **ESLint** | JavaScript/JSX linting |
| **eslint-plugin-react-hooks** | React hooks rules |
| **eslint-plugin-react-refresh** | Vite refresh compatibility |

### Version Control Patterns
- **Gitignore Patterns**: `node_modules/`, `dist/`, `__pycache__/`
- **Environment Variables**: `.env` (not versioned)

---

## Architecture & Design Patterns

### Backend Architecture
```
┌─────────────────────────────────────────┐
│ Flask REST API                          │
├─────────────────────────────────────────┤
│ Route Layer:                            │
│ • /api/twi-points                       │
│ • /api/detect (YOLO + Roboflow)         │
│ • /api/climate-stats (25-year CSV)      │
│ • /api/smart-insights (Gemini Stream)   │
│ • /api/forecast (16-day weather)        │
├─────────────────────────────────────────┤
│ Processing Layer:                       │
│ • Rasterio (geospatial)                 │
│ • NumPy (numerical)                     │
│ • PIL (image)                           │
│ • Inference SDK (CV)                    │
├─────────────────────────────────────────┤
│ Data Layer:                             │
│ • GeoTIFF (TWI)                         │
│ • CSV (climate)                         │
│ • JSON (cache)                          │
│ • File system (sat tiles)               │
└─────────────────────────────────────────┘
```

### Frontend Architecture
```
┌──────────────────────────────────────────┐
│ React App (Vite)                         │
├──────────────────────────────────────────┤
│ Components:                              │
│ • LandingPage (district selector)        │
│ • Dashboard (main orchestrator)          │
│ • MapViewer (Leaflet integration)        │
│ • TwiAnalysisTab                         │
│ • DetectionTab                           │
│ • ClimateDashboard (Recharts)            │
│ • SmartInsightsTab (SSE stream)          │
├──────────────────────────────────────────┤
│ State Management:                        │
│ • React Hooks (useState)                 │
│ • Component-level state                  │
├──────────────────────────────────────────┤
│ Styling:                                 │
│ • Tailwind CSS (utility-first)           │
│ • PostCSS + Autoprefixer                 │
└──────────────────────────────────────────┘
```

### Design Patterns

#### 1. **Pipeline Pattern**
- Request → Satellite Fetch → CV Detection → Result Caching → Response

#### 2. **Strategy Pattern**
- Different detection strategies (YOLO vs. Roboflow) selected at runtime

#### 3. **Factory Pattern**
- Geospatial client initialization (`get_genai_client()` with key rotation)

#### 4. **Observer Pattern (SSE)**
- Server streams Markdown events; client renders in real-time

#### 5. **Repository Pattern (Caching)**
- Abstraction layer for cached vs. fresh data retrieval

#### 6. **Template Method Pattern**
- `_run_pipeline()` shared between `/api/detect` and `/api/detect-custom`

---

## Data Formats & Storage

### File Organization
```
backend/
├── data/
│   ├── Korangi_TWI.tif                    (GeoTIFF)
│   ├── Karachi_25Years_Full_ML_Ready.csv  (Climate time-series)
│   └── climate_data_generated.json        (Processed climate)
├── models/
│   └── best.pt                            (YOLOv8 weights)
├── sat_cache/                             (Satellite tile cache)
├── detect_cache/                          (Detection JSON cache)
└── smart_insights.json                    (Cached AI outputs)
```

### Data Flow Diagram
```
┌─────────────────────────────────────────────────────────┐
│ Data Sources                                            │
├─────────────────────────────────────────────────────────┤
│ • GeoTIFF (Korangi_TWI.tif)                            │
│ • CSV (25-year climate)                                │
│ • ESRI Imagery (real-time)                             │
│ • Shapefiles (vector layers)                           │
└──────────────┬──────────────────────────────────────────┘
               ↓
┌─────────────────────────────────────────────────────────┐
│ Processing Pipeline                                     │
├─────────────────────────────────────────────────────────┤
│ • Rasterio reads GeoTIFF                               │
│ • NumPy analyzes TWI values                            │
│ • PIL stitches satellite tiles                         │
│ • YOLOv8 detects buildings                             │
│ • Roboflow segments LULC                               │
│ • Gemini generates insights                            │
└──────────────┬──────────────────────────────────────────┘
               ↓
┌─────────────────────────────────────────────────────────┐
│ Output Formats                                          │
├─────────────────────────────────────────────────────────┤
│ • JSON (API responses)                                 │
│ • GeoJSON (map features)                               │
│ • PNG/JPEG (rendered maps)                             │
│ • Markdown (AI recommendations)                        │
│ • CSV (climate export)                                 │
└─────────────────────────────────────────────────────────┘
```

### Caching Strategy
```
Level 1: File System Cache (Satellite)
├── Location: backend/sat_cache/
├── Key: f"{lat}_{lon}_z{zoom}.jpg"
├── TTL: Indefinite (manual clear)
└── Size: Grows with analysis requests

Level 2: Detection Cache (JSON)
├── Location: backend/detect_cache/
├── Key: f"custom_{uuid}.json" or f"patch_{id}.json"
├── TTL: Indefinite (manual clear)
└── Size: ~1-5KB per detection

Level 3: Smart Insights Cache (Single File)
├── Location: backend/smart_insights.json
├── Format: JSON with timestamp
├── TTL: Session-based
└── Reused: Across multiple requests
```

---

## Summary Statistics

### Lines of Code
- **Backend**: ~900 lines (Flask app) + ~50 lines (utilities)
- **Frontend**: ~2000+ lines (React components)
- **Total**: ~3000+ lines of application code

### API Endpoints
| Total | Implemented | Documented |
|---|---|---|
| 12+ | 12 | 10 |

### Dependencies
| Type | Count |
|---|---|
| **Backend Python** | 13 |
| **Frontend npm** | 7 main + 9 dev |
| **External APIs** | 4 |

### Performance Metrics
- **TWI Analysis**: <500ms (grid generation)
- **Satellite Fetch**: ~2-5 seconds (3×3 tile stitching)
- **YOLO Detection**: ~1-3 seconds (inference)
- **Roboflow Segmentation**: ~2-4 seconds (workflow)
- **Gemini Streaming**: 5-15 seconds (response generation)

---

## Technology Highlights

### Cutting-Edge Features
✨ **Real-time AI Streaming**: SSE-based Gemini recommendations  
✨ **Multi-modal Analysis**: 5 data streams (Hydro + CV + Climate + Soil + AI)  
✨ **Cross-geography Validation**: Methodology proven on Wuhan data  
✨ **Production-Grade Caching**: Multi-level strategy for performance  
✨ **Custom ML Models**: Fine-tuned YOLOv8 for Karachi buildings  

### Scalability Considerations
- **Stateless API Design**: Each request is independent
- **Configurable Patches**: Grid density adjustable (1-100 patches)
- **Cache-aware**: Reuses computations to minimize API calls
- **Cloud-ready**: Can be deployed on serverless platforms (Flask)

---

**Generated**: May 2026  
**Project**: Sponge City Karachi - AI-Powered Urban Flood Intelligence  
**Repository**: FYP-2-Sponge-City-Karachi
