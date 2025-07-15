# 🏗️ Build Instructions - LMT Pipeline Web

## Overview

This guide provides comprehensive instructions for building and setting up the LMT Pipeline Web application from source code. Follow these steps to get your development environment ready.

## 📋 Table of Contents

1. [Prerequisites](#prerequisites)
2. [Environment Setup](#environment-setup)
3. [Dependencies Installation](#dependencies-installation)
4. [Configuration](#configuration)
5. [Database Setup](#database-setup)
6. [Build Process](#build-process)
7. [Testing Build](#testing-build)
8. [Troubleshooting](#troubleshooting)

## 🔧 Prerequisites

### System Requirements

- **Operating System**: Linux (Ubuntu 20.04+ recommended), macOS, or Windows with WSL
- **Python**: 3.8 or higher
- **Memory**: 4GB RAM minimum, 8GB recommended
- **Storage**: 10GB available space
- **Network**: Internet access for package installation

### Required Software

#### Python Environment

```bash
# Check Python version
python3 --version

# Should output: Python 3.8.x or higher
```

#### Git

```bash
# Install Git (Ubuntu/Debian)
sudo apt update
sudo apt install git

# Install Git (macOS)
brew install git

# Verify installation
git --version
```

#### SSH Access

```bash
# Test SSH access to LMT server
ssh lmthelpdesk_umass_edu@unity.rc.umass.edu

# Should connect successfully
```

## 🐍 Environment Setup

### Step 1: Clone Repository

```bash
# Clone the repository
git clone https://github.com/your-org/pipeline_web.git
cd pipeline_web

# Verify repository structure
ls -la
```

### Step 2: Create Virtual Environment

```bash
# Create virtual environment
python3 -m venv env

# Activate virtual environment
# On Linux/macOS:
source env/bin/activate

# On Windows:
env\Scripts\activate

# Verify activation
which python
# Should show: /path/to/pipeline_web/env/bin/python
```

### Step 3: Upgrade pip

```bash
# Upgrade pip to latest version
pip install --upgrade pip

# Verify pip version
pip --version
```

## 📦 Dependencies Installation

### Step 1: Install Core Dependencies

```bash
# Install all dependencies from requirements.txt
pip install -r requirements.txt

# Verify installation
pip list
```

### Step 2: Install Development Dependencies

```bash
# Install development tools
pip install pytest pytest-cov black flake8 mypy pre-commit

# Install additional development dependencies
pip install ipython jupyter notebook
```

### Step 3: Verify Dependencies

```bash
# Test core imports
python -c "
import flask
import dash
import pandas as pd
import paramiko
import sqlalchemy
print('All core dependencies installed successfully')
"
```

### Dependency Details

#### Core Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| Flask | 2.3.x | Web framework |
| Dash | 2.14.x | Interactive web applications |
| SQLAlchemy | 2.0.x | Database ORM |
| Paramiko | 3.3.x | SSH client |
| Pandas | 2.0.x | Data manipulation |
| Werkzeug | 2.3.x | WSGI utilities |

#### Development Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| pytest | 7.4.x | Testing framework |
| black | 23.7.x | Code formatting |
| flake8 | 6.0.x | Code linting |
| mypy | 1.5.x | Type checking |
| pre-commit | 3.4.x | Git hooks |

## ⚙️ Configuration

### Step 1: Create Configuration File

```bash
# Copy example configuration
cp config.yaml.example config.yaml

# Edit configuration file
nano config.yaml
```

### Step 2: Configure Settings

Edit `config.yaml` with your environment settings:

```yaml
database:
  con: sqlite:///users.db

path:
  work_lmt: /home/lmt/work_lmt
  prefix: /pipeline_web/

session:
  init_session: session-0

ssh:
  username: your_ssh_username
  hostname: unity.rc.umass.edu

pipeline_user:
  username: pipeline_web

github:
  api_url: https://api.github.com/orgs/lmtoy/repos
  repo_prefix: lmtoy_

authentication:
  csv_file: lmt_archive_user_info_20250702.csv
  csv_path: .
```

### Step 3: Set Environment Variables

```bash
# Set environment variables
export FLASK_ENV=development
export SECRET_KEY=your-secret-key-here
export WORK_LMT_USER=pipeline_web

# Add to shell profile (optional)
echo 'export FLASK_ENV=development' >> ~/.bashrc
echo 'export SECRET_KEY=your-secret-key-here' >> ~/.bashrc
echo 'export WORK_LMT_USER=pipeline_web' >> ~/.bashrc
```

## 🗄️ Database Setup

### Step 1: Initialize Database

```python
# Run database initialization
python -c "
from my_server import db, server
with server.app_context():
    db.create_all()
    print('Database tables created successfully')
"
```

### Step 2: Verify Database

```bash
# Check database file
ls -la users.db

# Check database schema
sqlite3 users.db ".schema"
```

### Step 3: Add Test Users (Optional)

```python
# Add test user to database
python -c "
from db.users_mgt import add_user
add_user(
    username='test_user',
    password='test_password',
    email='test@example.com',
    is_admin=False
)
print('Test user added successfully')
"
```

## 🔨 Build Process

### Step 1: Code Quality Checks

```bash
# Format code
black .

# Lint code
flake8 .

# Type checking
mypy .

# Run tests
pytest tests/
```

### Step 2: Pre-commit Setup

```bash
# Install pre-commit hooks
pre-commit install

# Run pre-commit on all files
pre-commit run --all-files
```

### Step 3: Build Verification

```bash
# Test application startup
python app.py --port 8080 &
sleep 5
curl -f http://localhost:8080
kill %1
```

## 🧪 Testing Build

### Step 1: Run Unit Tests

```bash
# Run all tests
pytest tests/

# Run with coverage
pytest --cov=. tests/

# Run specific test category
pytest tests/test_csv_auth.py
pytest tests/test_pid_auth.py
```

### Step 2: Run Integration Tests

```bash
# Test application integration
python tests/test_app_integration.py

# Test web interface
python tests/test_web_login.py
```

### Step 3: Test Authentication

```bash
# Test CSV authentication
python tests/test_csv_auth.py

# Test PID authentication
python tests/test_pid_auth.py

# Test specific PID
python tests/test_specific_pid.py --pid 2023-S1-US-17
```

### Step 4: Test SSH Integration

```bash
# Test SSH connection
python -c "
from utils.project_function import execute_ssh_command
result = execute_ssh_command('echo \"SSH test successful\"')
print(result['stdout'])
"
```

## 🚀 Running the Application

### Development Mode

```bash
# Run in development mode
python app.py --port 8080

# Or with debug mode
FLASK_DEBUG=1 python app.py --port 8080
```

### Production Mode

```bash
# Run with gunicorn
gunicorn -w 4 -b 0.0.0.0:8000 app:server

# Or with custom configuration
gunicorn -c gunicorn.conf.py app:server
```

## 🔍 Build Verification

### Step 1: Health Checks

```bash
# Check application health
curl -f http://localhost:8080

# Check database connectivity
python -c "from my_server import db; print('Database OK')"

# Check SSH connectivity
python -c "from utils.project_function import execute_ssh_command; print('SSH OK')"
```

### Step 2: Functionality Tests

```bash
# Test configuration loading
python -c "from config_loader import load_config; print('Config OK')"

# Test authentication system
python -c "from db.csv_auth import CSVAuthManager; print('Auth OK')"

# Test utility functions
python -c "from utils.project_function import get_source; print('Utils OK')"
```

## 🛠️ Troubleshooting

### Common Build Issues

#### Python Version Issues

```bash
# Check Python version
python3 --version

# If version is too old, install newer Python
sudo apt update
sudo apt install python3.9 python3.9-venv python3.9-dev
```

#### Dependency Installation Issues

```bash
# Clear pip cache
pip cache purge

# Upgrade pip
pip install --upgrade pip

# Install with verbose output
pip install -v -r requirements.txt
```

#### Virtual Environment Issues

```bash
# Recreate virtual environment
deactivate
rm -rf env
python3 -m venv env
source env/bin/activate
pip install -r requirements.txt
```

#### Database Issues

```bash
# Remove and recreate database
rm -f users.db
python -c "
from my_server import db, server
with server.app_context():
    db.create_all()
"
```

#### SSH Connection Issues

```bash
# Test SSH connection manually
ssh lmthelpdesk_umass_edu@unity.rc.umass.edu

# Check SSH key permissions
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub

# Test with verbose output
ssh -v lmthelpdesk_umass_edu@unity.rc.umass.edu
```

### Performance Issues

#### Memory Issues

```bash
# Check memory usage
free -h

# Monitor Python process
ps aux | grep python
```

#### Disk Space Issues

```bash
# Check disk space
df -h

# Clean up temporary files
find . -name "*.pyc" -delete
find . -name "__pycache__" -delete
```

### Network Issues

#### Port Conflicts

```bash
# Check if port is in use
netstat -tulpn | grep :8080

# Kill process using port
sudo kill -9 <PID>
```

#### Firewall Issues

```bash
# Check firewall status
sudo ufw status

# Allow port through firewall
sudo ufw allow 8080
```

## 📊 Build Metrics

### Performance Benchmarks

```bash
# Measure startup time
time python app.py --port 8080

# Measure test execution time
time pytest tests/

# Measure memory usage
python -m memory_profiler app.py
```

### Code Quality Metrics

```bash
# Generate coverage report
pytest --cov=. --cov-report=html tests/

# Generate linting report
flake8 --format=html --htmldir=flake8-report .

# Generate type checking report
mypy --html-report mypy-report .
```

## 🔄 Continuous Integration

### GitHub Actions Setup

Create `.github/workflows/build.yml`:

```yaml
name: Build and Test

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.9'
    
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
        pip install pytest pytest-cov black flake8 mypy
    
    - name: Run tests
      run: |
        pytest --cov=. tests/
    
    - name: Check code formatting
      run: |
        black --check .
    
    - name: Lint code
      run: |
        flake8 .
    
    - name: Type check
      run: |
        mypy .
```

---

**Next Steps**: After successful build, check out the [Deployment Guide](./deployment.md) for production deployment instructions or the [Development Guide](./development-guide.md) for development workflows.