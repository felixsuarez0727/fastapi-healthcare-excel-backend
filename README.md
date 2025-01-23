# Excel Uploader For Health Care - Python Backend

This is the backend for the Excel Uploader For Health Care project, a REST API built with FastAPI and MySql

## Requirements ❗️

- pip
- Python
- Docker
- MySQL


First, make sure you have Python and pip installed on your system.
Next, navigate to your project directory where the requirements.txt file is located.

It is recommended to create a virtual environment before installing the requirements:

```bash
python -m venv venv
```

Activate the virtual environment:
- On Windows:
```bash
venv\Scripts\activate
```

Now, install the requirements with pip:
```bash
pip install -r requirements.txt
```
This command will install all the dependencies listed in the requirements.txt file.

## Project Structure 📦

```bash
\healthcare_backend/
│
├── database
├── models
├── Dockerfile
├── healthcare.py
├── Readme.me
├── requirements.txt
└── .env
```

## Setting ⚙️

1. Clone this repository with: 

```bash
`git clone <URL_Repositori>`
```

2. Create a virtual environment

3. Make sure the `Dockerfile` is configured correctly.

4. Edit file database\MySQLConnection.py to setup the MySQL DataBase Credentials.

## Ejecution 🚀

1. Build the containers 

```bash
docker build -t my-healthcare-xls .
```

2. Run the container:
```bash
docker run -p 8000:8000 my-healthcare-xls
```

2. The API will be available in:

```bash
`http://localhost:8000`
```

## Endpoints

- `POST /process-file/`: Process patients' XLS File 
- `GET /patient-record/`: Gets the patients' list 



