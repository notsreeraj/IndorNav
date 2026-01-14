# Indoor Navigation Platform

## Vision
A configurable indoor navigation platform that lets organizations turn their floor plans into living, navigable maps.

## MVP Scope
- One admin user
- One domain (organization)
- One building with multiple floors
- Editable vector maps (GeoJSON-based)
- Simple point-to-point navigation

## Tech Stack
- **Backend**: ASP.NET Core (.NET 8)
- **Frontend**: Angular 18+ with Leaflet
- **Database**: PostgreSQL + PostGIS
- **Containerization**: Docker Compose
- **CAD Processing**: GDAL/OGR

## Quick Start
```bash
docker-compose up