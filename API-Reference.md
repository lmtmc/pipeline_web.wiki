# LMT Pipeline Web - API Reference

## Overview

The LMT Pipeline Web application is a Dash/Flask-based web interface for managing Large Millimeter Telescope (LMT) pipeline jobs and configurations. This document provides a comprehensive reference for all available functionality, data structures, and integration points.

## Table of Contents

1. [Application Architecture](#application-architecture)
2. [Authentication System](#authentication-system)
3. [Core Functions](#core-functions)
4. [Dash Callbacks](#dash-callbacks)
5. [Data Structures](#data-structures)
6. [Configuration](#configuration)
7. [SSH Integration](#ssh-integration)
8. [Database Models](#database-models)
9. [Error Handling](#error-handling)
10. [Usage Examples](#usage-examples)

## Application Architecture

### Main Components

- **Flask Server** (`my_server.py`): Core server with authentication and database setup
- **Dash Application** (`app.py`): Main web interface with routing and callbacks
- **Views** (`views/`): UI components and layouts
- **Utils** (`utils/`): Core business logic and utility functions
- **Database** (`db/`): Authentication and user management

### Technology Stack

- **Backend**: Flask, SQLAlchemy, Flask-Login
- **Frontend**: Dash, Dash Bootstrap Components, AG-Grid
- **Authentication**: CSV-based + SQLite database
- **SSH**: Paramiko for remote command execution
- **Caching**: Flask-Caching with filesystem backend

## Authentication System

### CSV Authentication

The application supports PID-based authentication using CSV files:

```python
# Configuration in config.yaml
authentication:
  csv_file: lmt_archive_user_info_20250702.csv
  csv_path: .
```

**CSV Structure:**
- `username`: Project ID (PID)
- `password`: Hashed password
- `api_token`: Optional API token
- `expiration`: Token expiration date

### Database Authentication

Fallback authentication using SQLite database:

```python
# Database configuration
SQLALCHEMY_DATABASE_URI = 'sqlite:///users.db'
```

### User Model

```python
class User(UserMixin, db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(50), unique=True, index=True)
    email = db.Column(db.String(50), unique=True, index=True)
    password = db.Column(db.String(80))
    is_admin = db.Column(db.Boolean, default=False)
    jobs = db.relationship('Job', backref="user", lazy='dynamic')
```

## Core Functions

### Project Management

#### `get_source(pid)`
Retrieves source information for a given Project ID.

**Parameters:**
- `pid` (str): Project ID

**Returns:**
- `dict`: Source information including observations and metadata

**Example:**
```python
source_info = get_source('2023-S1-US-17')
```

#### `get_session_info(default_session, pid_path)`
Gets session information for a project.

**Parameters:**
- `default_session` (str): Default session name
- `pid_path` (str): Project directory path

**Returns:**
- `list`: List of session dictionaries with name and path

**Example:**
```python
sessions = get_session_info('session-0', '/path/to/project')
```

### Runfile Management

#### `find_runfiles(folder_path, pid)`
Finds runfiles for a specific project.

**Parameters:**
- `folder_path` (str): Directory to search
- `pid` (str): Project ID

**Returns:**
- `list`: List of matching runfile names

#### `df_runfile(filename)`
Reads and parses a runfile into a pandas DataFrame.

**Parameters:**
- `filename` (str): Path to runfile

**Returns:**
- `pandas.DataFrame`: Parsed runfile data

#### `save_runfile(df, runfile_path)`
Saves DataFrame back to runfile format.

**Parameters:**
- `df` (pandas.DataFrame): Data to save
- `runfile_path` (str): Output file path

### Job Management

#### `execute_remote_submit(pid, runfile, session)`
Submits a job to the remote server.

**Parameters:**
- `pid` (str): Project ID
- `runfile` (str): Runfile path
- `session` (str): Session name

**Returns:**
- `dict`: Command execution result

#### `check_runfile_job_status(runfile_path)`
Checks the status of jobs for a runfile.

**Parameters:**
- `runfile_path` (str): Path to runfile

**Returns:**
- `dict`: Job status information

#### `cancel_slurm_job(job_id)`
Cancels a SLURM job.

**Parameters:**
- `job_id` (str): SLURM job ID

**Returns:**
- `dict`: Cancellation result

### Session Management

#### `save_session(pid_path, name)`
Creates a new session.

**Parameters:**
- `pid_path` (str): Project directory path
- `name` (str): Session name

#### `delete_session(pid_path, active_session)`
Deletes a session.

**Parameters:**
- `pid_path` (str): Project directory path
- `active_session` (str): Session to delete

#### `clone_session_command`
SSH command for cloning sessions.

## Dash Callbacks

### Main Application Callbacks

#### Page Routing Callback
```python
@app.callback(
    [Output('navbar-container', 'children'),
     Output('body-content', 'children'),
     Output('data-store', 'data', allow_duplicate=True)],
    Input('url', 'pathname'),
    State('data-store', 'data'),
    prevent_initial_call=True
)
```

**Purpose:** Handles page routing and navigation
**Routes:**
- `/` - Root page (login or dashboard)
- `/login` - Login page
- `/admin` - Admin interface
- `/project/{pid}` - Project-specific page
- `/help` - Help page
- `/logout` - Logout functionality

### Project Layout Callbacks

The project layout contains numerous callbacks for:
- Session management
- Runfile operations
- Table editing
- Job submission
- Status monitoring

**Key Callback Categories:**

1. **Session Management:**
   - Session creation/cloning
   - Session deletion
   - Session switching

2. **Runfile Operations:**
   - Runfile loading
   - Runfile editing
   - Runfile cloning
   - Runfile deletion

3. **Table Operations:**
   - Row selection
   - Row editing
   - Row deletion
   - Row cloning

4. **Job Management:**
   - Job submission
   - Status checking
   - Job cancellation

## Data Structures

### Data Store
```python
DATA_STORE_INIT = {
    'pid': None,                    # Current Project ID
    'runfile': None,                # Selected runfile
    'source': {},                   # Source information
    'selected_row': None,           # Selected table row
    'selected_runfile': None,       # Selected runfile
    'selected_session': None,       # Selected session
    'selected_project': None        # Selected project
}
```

### Session Information
```python
session_info = {
    'name': 'session-0',           # Session name
    'path': '/path/to/session'     # Session directory path
}
```

### Job Information
```python
job_info = {
    'id': 123,                     # Job ID
    'title': 'Job Title',          # Job title
    'create_time': '2023-01-01',   # Creation time
    'username': 'user123'          # Username
}
```

## Configuration

### Main Configuration (`config.yaml`)

```yaml
database:
  con: sqlite:///users.db

path:
  work_lmt: /home/lmt/work_lmt
  prefix: /pipeline_web/

session:
  init_session: session-0

ssh:
  username: lmthelpdesk_umass_edu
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

### Environment Variables

- `SECRET_KEY`: Flask secret key
- `WORK_LMT_USER`: Pipeline user for SSH commands

## SSH Integration

### SSH Commands

The application uses SSH to execute remote commands on the LMT server:

```python
# Available commands
dispatch_command = 'lmtoy_dispatch/lmtoy_dispatch_session.sh'
mk_runs_command = 'lmtoy_dispatch/lmtoy_mk_runs.sh'
make_summary_command = 'lmtoy_dispatch/lmtoy_make_summary.sh'
clone_session_command = 'lmtoy_dispatch/lmtoy_clone_session.sh'
```

### SSH Configuration

```python
hostname = config['ssh']['hostname']      # unity.rc.umass.edu
username = config['ssh']['username']      # lmthelpdesk_umass_edu
```

## Database Models

### User Model
```python
class User(UserMixin, db.Model):
    __tablename__ = 'user'
    
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(50), unique=True, index=True)
    email = db.Column(db.String(50), unique=True, index=True)
    password = db.Column(db.String(80))
    is_admin = db.Column(db.Boolean, default=False)
    jobs = db.relationship('Job', backref="user", lazy='dynamic')
```

### Job Model
```python
class Job(db.Model):
    __tablename__ = 'job'
    
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(100), nullable=False, index=True)
    session = db.Column(db.Text, nullable=False)
    create_time = db.Column(db.DateTime, nullable=False, default=datetime.utcnow, index=True)
    username = db.Column(db.String(50), db.ForeignKey('user.username', ondelete='CASCADE'), nullable=False)
```

## Error Handling

### HTTP Error Handlers

```python
@server.errorhandler(404)
def not_found_error(error):
    return {'error': 'Not Found'}, 404

@server.errorhandler(500)
def internal_error(error):
    db.session.rollback()
    return {'error': 'Internal Server Error'}, 500
```

### Exception Handling

The application includes comprehensive error handling for:
- SSH connection failures
- File system operations
- Database operations
- Authentication failures
- Job submission errors

## Usage Examples

### Starting the Application

```bash
# Local development
python app.py --port 8080

# With custom port
python app.py --port 9000
```

### Authentication Flow

1. **Login:**
   ```python
   # User enters PID and password
   # System checks CSV authentication first
   # Falls back to database authentication
   ```

2. **Session Management:**
   ```python
   # Create new session
   save_session(pid_path, "session-1")
   
   # Clone existing session
   execute_ssh_command(f"{clone_session_command} {pid} {session}")
   ```

3. **Job Submission:**
   ```python
   # Submit job
   result = execute_remote_submit(pid, runfile, session)
   
   # Check status
   status = check_runfile_job_status(runfile_path)
   ```

### File Operations

```python
# Find runfiles
runfiles = find_runfiles(session_path, pid)

# Read runfile
df = df_runfile(runfile_path)

# Save runfile
save_runfile(df, runfile_path)
```

## Integration Points

### External Systems

1. **SLURM Job Scheduler:** Job submission and monitoring
2. **GitHub API:** Repository management
3. **Email System:** Job notifications
4. **SSH Server:** Remote command execution

### Data Sources

1. **CSV Files:** User authentication data
2. **SQLite Database:** User and job data
3. **File System:** Runfiles and session data
4. **Remote Server:** Project data and job status

## Security Considerations

1. **Authentication:** Password hashing with PBKDF2
2. **Session Management:** Flask-Login with strong session protection
3. **SSH:** Secure remote command execution
4. **File Access:** Path validation and sanitization
5. **CSRF Protection:** Built into Flask framework

## Performance Optimization

1. **Caching:** Flask-Caching for user lookups
2. **Database Indexing:** Optimized queries with indexes
3. **Lazy Loading:** Database relationships loaded on demand
4. **Connection Pooling:** SSH connection reuse

## Monitoring and Logging

### Log Files

- `app.log`: Main application logs
- `admin_page.log`: Admin interface logs
- `ui_utils.log`: UI utility logs
- `repo_utils.log`: Repository utility logs
- `login.log`: Authentication logs
- `session.log`: Session management logs

### Log Levels

- `DEBUG`: Detailed debugging information
- `INFO`: General information
- `WARNING`: Warning messages
- `ERROR`: Error messages
- `CRITICAL`: Critical errors

---

This API reference provides a comprehensive overview of the LMT Pipeline Web application's functionality, architecture, and integration points. For specific implementation details, refer to the individual source files and the project's README documentation. 