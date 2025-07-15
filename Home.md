# 🏠 Home - LMT Pipeline Web

## Overview

LMT Pipeline Web is a comprehensive web-based interface for managing Large Millimeter Telescope (LMT) pipeline jobs and configurations. Built with Flask and Dash, it provides astronomers and researchers with an intuitive way to manage their observational data processing workflows.

## 🎯 Key Features

- **🔐 PID-based Authentication**: Secure login using Project IDs with CSV-based user management
- **📁 Session Management**: Create, clone, and manage project sessions
- **📄 Runfile Management**: View, edit, clone, and delete runfiles
- **🚀 Job Submission**: Submit pipeline jobs with email notifications
- **📊 Job Status Tracking**: Monitor job execution status in real-time
- **📋 Table Management**: Edit, delete, and clone table rows
- **👨‍💼 Admin Interface**: Administrative tools for user and system management
- **🔗 SSH Integration**: Seamless remote command execution
- **📧 Email Notifications**: Automated job status notifications

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- SSH access to LMT server
- Access to LMT work directory

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd pipeline_web

# Create virtual environment
python3 -m venv env
source env/bin/activate  # On Windows: env\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure the application
cp config.yaml.example config.yaml
# Edit config.yaml with your settings

# Run the application
python app.py --port 8080
```

### First Steps

1. **Access the Application**: Open your browser and navigate to `http://localhost:8080`
2. **Login**: Use your Project ID (PID) and password to log in
3. **Select a Project**: Choose your project from the available list
4. **Manage Sessions**: Create or select a session for your work
5. **Submit Jobs**: Upload runfiles and submit pipeline jobs

## 🏗️ System Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Web Browser   │    │   Dash Frontend │    │   Flask Backend │
│                 │◄──►│                 │◄──►│                 │
│   User Interface│    │   UI Components │    │   Business Logic│
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                                       │
                                                       ▼
                                              ┌─────────────────┐
                                              │   SSH Server    │
                                              │  (LMT Cluster)  │
                                              │                 │
                                              │  Job Execution  │
                                              │  File Management│
                                              └─────────────────┘
```

## 📋 System Requirements

### Server Requirements

- **Operating System**: Linux (Ubuntu 20.04+ recommended)
- **Python**: 3.8 or higher
- **Memory**: 4GB RAM minimum, 8GB recommended
- **Storage**: 10GB available space
- **Network**: SSH access to LMT server

### Client Requirements

- **Browser**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **JavaScript**: Enabled
- **Network**: Access to server port

### Dependencies

- **Backend**: Flask, SQLAlchemy, Flask-Login, Paramiko
- **Frontend**: Dash, Dash Bootstrap Components, AG-Grid
- **Database**: SQLite (default), PostgreSQL (optional)
- **Caching**: Flask-Caching

## 🔧 Configuration

### Basic Configuration

Edit `config.yaml` to configure your environment:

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

authentication:
  csv_file: lmt_archive_user_info_20250702.csv
  csv_path: .
```

### Environment Variables

```bash
export FLASK_ENV=development
export SECRET_KEY=your-secret-key
export WORK_LMT_USER=pipeline_web
```

## 📊 Supported File Formats

- **Runfiles**: Text-based configuration files
- **CSV**: User authentication data
- **SQLite**: Database storage
- **Log files**: Application and job logs

## 🔐 Security Features

- **Password Hashing**: PBKDF2 with SHA256
- **Session Management**: Secure session handling
- **CSRF Protection**: Built-in CSRF protection
- **Input Validation**: Comprehensive input sanitization
- **SSH Security**: Secure remote command execution

## 📈 Performance

- **Response Time**: < 2 seconds for most operations
- **Concurrent Users**: Supports 50+ concurrent users (under testing)
- **Job Queue**: Handles 100+ queued jobs (under testing)
- **File Operations**: Optimized for large file handling (under developing)

## 🆘 Getting Help

### Documentation

- [Workflow Guide](./workflow.md) - Learn how to use the system
- [API Reference](./api-reference.md) - Technical documentation
- [Development Guide](./development-guide.md) - For contributors

### Support

- **Email**: lmt-support@umass.edu
- **Issues**: [GitHub Issues](https://github.com/your-org/pipeline_web/issues)
- **Documentation**: [Full Documentation](./README.md)

### Common Issues

- **Login Problems**: Check your PID and password
- **SSH Issues**: Verify SSH access to LMT server
- **Job Failures**: Check job logs and server status
- **Performance**: Monitor system resources

## 🔄 What's New

### Version 2.0 (Latest)

- ✨ New user interface with improved navigation
- 🔐 Enhanced authentication system
- 📊 Real-time job status monitoring
- 📧 Improved email notifications
- 🛠️ Better error handling and logging

### Upcoming Features

- 🔄 Forgot Password Button
- 🔗 For long-running or robust background monitoring, a dedicated background worker (like Celery or a cron job) is recommended

---

**Ready to get started?** Check out the [Workflow Guide](./workflow.md) to learn how to use the system effectively.
