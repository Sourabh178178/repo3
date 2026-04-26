# repo3



PART:A
************************************************************************************************************************************************************************************************************************

pg3/app.py:
-----------------

from flask import Flask
app = Flask(__name__)

@app.route('/')
def home():
    return "Hello from Dockerized Flask App!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)





pg3/requirements.txt
------------------------------

flask


pg3/Dockerfile
-------------------------

FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]





COMMANDS

In the terminal:
	  ------------	

inside the project folder(pg3)

docker build -t pg3 .

docker run -p 8095:5000 pg3

Go to:
http://localhost:8095


docker login
docker tag pg3 yourusername/pg3
docker push yourusername/pg3

docker build -t pg3 .

*************************************************************************************************************************************************************************************************************************

PART B: MultiContainerization


create a folder: pgm-3_Multicontainer
			--------------------------------


pgm-3_Multicontainer\
├── app1\
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── app2\
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
└── docker-compose.yml



app1\app.py:
-------------------

from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return "Hello from App 1!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)




app1\requirements.txt:
-------------------------------
flask




app1/Dockerfile:
----------------------

FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]




app2\app.py:
-----------------

import requests

response = requests.get("http://app1:5000/")
print("Response from App 1:", response.text)





app2/requirements:
-------------------------

requests



app2/Dockerfile:
---------------------

FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY app.py .
CMD ["python", "app.py"]




docker-compose.yml:
------------------------------

version: "3.9"
services:
  app1:
    build: ./app1
    container_name: app1
    ports:
      - "5000:5000"
  app2:
    build: ./app2
    depends_on:
      - app1



Into the "TERMINAL" inside project folder(pgm-3_Multicontainer):
----------------------------

command:       docker-compose up --build

Open: http://localhost:5000


Also verify in Docker Desktop:
Docker Desktop → Containers → you should see:

✅ app1 → running
✅ app2 → completed (it just prints and exits)

