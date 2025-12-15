# DR QA Dashboard

Real-time QA monitoring dashboard for DR (Delivery Report) photo verification submissions. Originally designed for fiber network installation documentation via Telegram bot.

## Features

- **Real-time Session Monitoring** - Track active verification sessions
- **11-Step Photo Workflow** - House photo, cable routing, ONT installation, power meter readings, etc.
- **AI-Powered QA Scoring** - Automatic pass/fail/review classification
- **Photo Viewer** - Lightbox with zoom and navigation
- **WebSocket Updates** - Live updates without page refresh
- **Project Filtering** - Filter by project (Lawley, Mohadin, Mamelodi, etc.)
- **Status Filtering** - Active, Completed, Needs Review
- **Search** - Quick search by DR number

## Verification Steps

| Step | Name | Critical | Description |
|------|------|----------|-------------|
| 1 | House Photo | No | Property identification |
| 2 | Cable from Pole | No | Aerial fiber drop documentation |
| 3 | Cable Entry Outside | Yes | Where cable enters building |
| 4 | Cable Entry Inside | No | Internal cable routing |
| 5 | Wall for Installation | No | Mounting bracket and power outlet |
| 6 | ONT Back After Install | No | Fiber and power connections |
| 7 | Power Meter Reading | Yes | Signal strength (-24dBm or better) |
| 8 | ONT Barcode/Serial | Yes | Asset tracking (must start with ALCL) |
| 9 | UPS Serial Number | Yes | Backup power asset tracking |
| 10 | Final Installation | Yes | Complete installation with all equipment |
| 11 | Green Lights | Yes | ONT operational verification |

## QA Scoring

| Score | Status | Action |
|-------|--------|--------|
| >= 80 | PASS | Approved |
| 50-79 | NEEDS REVIEW | Manual review required |
| < 50 | FAIL | Rejected |

## Quick Start

### Using Docker Compose (Recommended)

```bash
# Clone the repository
git clone https://github.com/VeloF2025/dr-qa-dashboard.git
cd dr-qa-dashboard

# Copy environment file
cp .env.example .env

# Edit .env with your settings
nano .env

# Start the dashboard
docker compose up -d

# Access at http://localhost:8082
```

### Manual Installation

```bash
# Install dependencies
pip install -r infrastructure/requirements-dr-dashboard.txt

# Set environment variables
export DR_PHOTO_API_URL=http://your-api:8001
export API_PORT=8082

# Run the server
python apps/dr-dashboard/server.py --port 8082
```

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DR_PHOTO_API_URL` | `http://localhost:8001` | DR Photo API endpoint |
| `API_PORT` | `8082` | Dashboard port |
| `API_HOST` | `0.0.0.0` | Host to bind to |
| `DATABASE_URL` | - | PostgreSQL connection (optional) |
| `REDIS_URL` | `redis://localhost:6379` | Redis for WebSocket pub/sub (optional) |

### Data Directories

The dashboard reads photos and sessions from:
- `data/dr_photos/` - Photo files organized by project/DR
- `data/dr_sessions/` - Session JSON files from Telegram bot

#### Photo Directory Structure

```
data/dr_photos/
├── Lawley/
│   ├── DR1234567/
│   │   ├── step1_house_photo.jpg
│   │   ├── step2_cable_pole.jpg
│   │   └── ...
│   └── DR1234568/
├── Mohadin/
└── Mamelodi/
```

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Dashboard UI |
| `/health` | GET | Health check |
| `/api/v1/dr-dashboard/sessions` | GET | List sessions |
| `/api/v1/dr-dashboard/sessions/{dr}` | GET | Session details |
| `/api/v1/dr-dashboard/sessions/{dr}/photos` | GET | Session photos |
| `/api/v1/dr-dashboard/available-drs` | GET | List DRs with photos |
| `/ws` | WS | WebSocket for real-time updates |

## Integration with DR Photo API

The dashboard integrates with a DR Photo API for AI-powered photo evaluation. Configure `DR_PHOTO_API_URL` to point to your API.

Expected API endpoints:
- `GET /api/sessions/{dr}?project={project}` - Session data
- `GET /api/photos/{dr}?project={project}` - Photo list
- `POST /api/qa/evaluate/{dr}` - Trigger AI evaluation
- `GET /api/qa/status/{dr}?project={project}` - QA results

## Development

```bash
# Install dev dependencies
pip install -r infrastructure/requirements-dr-dashboard.txt

# Run with auto-reload
python apps/dr-dashboard/server.py --reload --port 8082

# Access API docs
open http://localhost:8082/docs
```

## Docker Build

```bash
# Build image
docker build -f infrastructure/Dockerfile.dr-dashboard -t dr-qa-dashboard .

# Run container
docker run -p 8082:8082 \
  -e DR_PHOTO_API_URL=http://your-api:8001 \
  -v ./data:/app/data \
  dr-qa-dashboard
```

## License

MIT License - See [LICENSE](LICENSE) for details.

## Credits

Developed as part of the BOSS (Business Operating System Solution) project for Velocity Fibre network installations.
