# Smart Waste Classifier

An intelligent IoT + Machine Learning system for automated waste classification and management. This project combines computer vision, embedded systems, and real-time analytics to create a smart solution for waste sorting and environmental monitoring.

## Overview

Smart Waste Classifier uses deep learning models to identify and classify waste materials (plastic, paper, organic, metal, glass, etc.) in real-time. The system integrates with IoT-enabled smart bins and provides a comprehensive dashboard for visualizing waste management metrics, trends, and predictions.

**Key Features:**
- Real-time waste classification using computer vision
- IoT device integration for smart bin management
- RESTful API for seamless integration
- Responsive web dashboard for analytics and monitoring
- Data persistence and historical tracking
- Support for multiple ML models and inference frameworks
- Edge computing capabilities for offline inference

## Project Structure

```
smart-waste-classifier/
│
├── ml/                              # Machine Learning module
│   ├── models/                      # Pre-trained model files
│   │   ├── waste_classifier_v1.h5   # TensorFlow/Keras model
│   │   └── waste_classifier_v1.onnx # ONNX format for portability
│   ├── training/                    # Training scripts and notebooks
│   │   ├── train.py                 # Main training script
│   │   ├── data_preprocessing.py    # Data cleaning and augmentation
│   │   └── evaluation.py            # Model evaluation metrics
│   ├── inference/                   # Inference and prediction
│   │   ├── predictor.py             # Prediction wrapper
│   │   └── model_utils.py           # Model loading and utilities
│   └── datasets/                    # Training data (gitignored)
│       └── .gitkeep
│
├── iot/                             # IoT and Hardware Integration
│   ├── firmware/                    # Embedded device code
│   │   ├── main.ino                 # Arduino/ESP32 main code
│   │   ├── sensor_handler.cpp       # Sensor communication
│   │   └── wifi_config.h            # WiFi configuration
│   ├── device_drivers/              # Hardware drivers
│   │   ├── camera_driver.py         # Camera interface
│   │   ├── servo_controller.py      # Actuator control
│   │   └── sensor_interface.py      # Sensor data collection
│   └── config/                      # Device configuration files
│       └── device_config.json       # Device settings template
│
├── backend/                         # Backend API and Services
│   ├── app.py                       # Flask/FastAPI application entry
│   ├── routes/                      # API endpoints
│   │   ├── classification.py        # Classification endpoints
│   │   ├── devices.py               # Device management
│   │   ├── analytics.py             # Analytics and reporting
│   │   └── health.py                # Health check endpoints
│   ├── services/                    # Business logic
│   │   ├── classifier_service.py    # Wrapper for ML inference
│   │   ├── device_service.py        # Device management logic
│   │   ├── data_service.py          # Data storage and retrieval
│   │   └── notification_service.py  # Alerts and notifications
│   ├── models/                      # Database models
│   │   ├── waste_record.py          # Waste classification records
│   │   ├── device.py                # Device information
│   │   └── user.py                  # User management
│   ├── middleware/                  # Custom middleware
│   │   ├── auth.py                  # Authentication
│   │   └── error_handler.py         # Error handling
│   └── requirements.txt             # Python dependencies
│
├── frontend/                        # Web Dashboard
│   ├── public/                      # Static assets
│   │   ├── index.html               # Main HTML file
│   │   └── favicon.ico
│   ├── src/                         # React/Vue source code
│   │   ├── components/              # Reusable UI components
│   │   │   ├── Dashboard.jsx        # Main dashboard
│   │   │   ├── DeviceCard.jsx       # Device display
│   │   │   ├── Chart.jsx            # Analytics chart
│   │   │   └── Navigation.jsx       # Navigation bar
│   │   ├── pages/                   # Page components
│   │   │   ├── Overview.jsx
│   │   │   ├── DeviceManagement.jsx
│   │   │   ├── Analytics.jsx
│   │   │   └── Settings.jsx
│   │   ├── services/                # API communication
│   │   │   └── api.js               # API client
│   │   ├── App.jsx                  # Root component
│   │   └── index.js                 # Entry point
│   ├── package.json                 # Node.js dependencies
│   └── .env.example                 # Environment variables template
│
├── database/                        # Database configurations
│   ├── schema/                      # Database schema definitions
│   │   └── init.sql                 # Initial schema setup
│   └── migrations/                  # Database migrations
│       └── .gitkeep
│
├── tests/                           # Test suites
│   ├── test_ml_model.py             # ML model tests
│   ├── test_api.py                  # API endpoint tests
│   ├── test_device_communication.py # IoT communication tests
│   └── conftest.py                  # Pytest configuration
│
├── docs/                            # Documentation
│   ├── ARCHITECTURE.md              # System architecture
│   ├── SETUP.md                     # Setup and installation guide
│   ├── API.md                       # API documentation
│   ├── HARDWARE.md                  # Hardware specifications
│
├── docker/                          # Docker configurations
│   ├── Dockerfile.backend           # Backend container
│   ├── Dockerfile.frontend          # Frontend container
│   └── docker-compose.yml           # Multi-container setup
│
├── scripts/                         # Utility scripts
│   ├── setup_db.py                  # Database initialization
│   ├── seed_data.py                 # Test data generation
│   └── deploy.sh                    # Deployment script
│
├── .env.example                     # Environment variables template
├── .gitignore                       # Git ignore rules
├── LICENSE                          # Project license
├── README.md                        # This file
└── docker-compose.yml               # Main docker-compose file
```

## Getting Started

### Prerequisites

- Python 3.8+
- Node.js 14+
- Docker & Docker Compose (optional)
- Arduino IDE or PlatformIO (for firmware)
- PostgreSQL or SQLite

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/XIVIX-Official/smart-waste-classifier.git
   cd smart-waste-classifier
   ```

2. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

3. **Using Docker (Recommended)**
   ```bash
   docker-compose up -d
   ```

4. **Manual Setup**
   
   Backend:
   ```bash
   cd backend
   pip install -r requirements.txt
   python app.py
   ```
   
   Frontend:
   ```bash
   cd frontend
   npm install
   npm start
   ```

### First Steps

- Visit `http://localhost:3000` for the dashboard
- API available at `http://localhost:5000`
- Refer to [SETUP.md](docs/SETUP.md) for detailed instructions

## System Architecture

The system follows a modular, scalable architecture:

- **IoT Layer**: Embedded devices capture images and sensor data
- **Inference Layer**: ML models classify waste in real-time (on-edge or cloud)
- **API Layer**: RESTful backend processes requests and manages data
- **Visualization Layer**: Web dashboard displays metrics and analytics

See [ARCHITECTURE.md](docs/ARCHITECTURE.md) for detailed diagrams and explanations.

## API Documentation

The backend provides a RESTful API for all operations. Key endpoints include:

- `POST /api/classify` - Classify waste from image
- `GET /api/devices` - List all registered devices
- `POST /api/devices` - Register new device
- `GET /api/analytics/summary` - Get waste statistics
- `GET /api/health` - Health check

See [API.md](docs/API.md) for complete documentation.

## ML Model

The waste classification model is built using TensorFlow/Keras and trained on a diverse dataset of waste images. The model supports the following waste categories:

- Plastic
- Paper/Cardboard
- Organic/Compostable
- Metal
- Glass
- Mixed/Contaminated

**Model Performance:**
- Accuracy: ~94%
- Inference Time: ~150ms (CPU), ~30ms (GPU)
- Model Size: ~85MB

For model details, training process, and performance metrics, see the ML module documentation.

## Features

### Current Features
- Real-time waste classification via camera input
- IoT device management and monitoring
- RESTful API with authentication
- Interactive web dashboard
- Historical data tracking and analytics
- Multiple waste category support

### Planned Features
- Multi-model inference optimization
- Mobile app for direct device control
- Predictive analytics for waste trends
- Integration with municipal waste systems
- Advanced reporting and export functionality
- Real-time notifications and alerts

## Hardware Requirements

For IoT devices:
- **Microcontroller**: ESP32 or Arduino with WiFi capability
- **Camera**: USB or MIPI CSI camera (2MP+)
- **Actuators**: Servo motors for bin compartments (optional)
- **Sensors**: Temperature, humidity, fill-level sensors

See [HARDWARE.md](docs/HARDWARE.md) for complete specifications and wiring diagrams.

## Development

### Running Tests

```bash
# Run all tests
pytest tests/

# Run specific test suite
pytest tests/test_ml_model.py -v

# Generate coverage report
pytest tests/ --cov=backend --cov=ml
```

### Adding New Features

1. Create a feature branch: `git checkout -b feature/your-feature`
2. Make your changes and commit: `git commit -am 'Add feature'`
3. Push to branch: `git push origin feature/your-feature`
4. Submit a pull request

## Deployment

### Using Docker Compose
```bash
docker-compose up -d
```

### Cloud Deployment
Refer to deployment guides in the `docs/` directory for:
- AWS deployment
- Google Cloud deployment
- Azure deployment
- Self-hosted options

## Configuration

Key configuration files:
- `.env` - Environment variables
- `backend/config.py` - Backend settings
- `frontend/.env` - Frontend API endpoints
- `iot/config/device_config.json` - Device settings

## Performance Metrics

- **Classification Throughput**: 10+ predictions per second
- **API Response Time**: <500ms average
- **Dashboard Load Time**: <2 seconds
- **Data Storage**: Supports 1M+ waste records
- **Concurrent Devices**: 100+ simultaneous connections

## Troubleshooting

### Common Issues

**GPU not detected**: Install CUDA and cuDNN for TensorFlow GPU support

**Port already in use**: Change port in `.env` or stop conflicting services

**Database connection error**: Verify database credentials in `.env`

See [SETUP.md](docs/SETUP.md) for more troubleshooting solutions.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Community & Support

- **Issues**: Report bugs or request features on GitHub Issues
- **Discussions**: Join community discussions for questions and ideas
- **Documentation**: Check the `docs/` folder for comprehensive guides
- **Email**: Contact us at info@codexustechnologies.com

## Citation

If you use this project in your research or work, please cite it as:

```bibtex
@software{smartwasteclassifier2025,
  author = {XIVIX Team},
  title = {Smart Waste Classifier: IoT + ML System for Waste Classification},
  year = {2025},
  url = {https://github.com/XIVIX-Official/smart-waste-classifier}
}
```

---

**Powered by XIVIX**