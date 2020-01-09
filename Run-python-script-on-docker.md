## 1 Directy Run
 
1.pull the python image
> lucydeMacBook-Pro:~ lucy$ docker pull python:3.7

2.check python image
> lucydeMacBook-Pro:~ lucy$ docker images python:3.7

3.run python script
> lucydeMacBook-Pro:~ lucy$ docker run -v "$PWD":/usr/src/myapp -w /usr/src/myapp python:3.7 python file/pyth.py
Python version: python:3.7
Python script path: file/pyth.py

<br/>

## 2 Using Dockerfile

including these 3 files: Dockerfile, app.py, requirements.txt

1.In the python project create dockerfile 
```
# Use an official Python runtime as a parent image
FROM python:3.7

# Set the working directory to /app
WORKDIR /app

# Copy the current directory contents into the container at /app
COPY . /app

# Install any needed packages specified in requirements.txt
#RUN pip install --trusted-host pypi.python.org -r requirements.txt
RUN pip install -r requirements.txt

# Make port 80 available to the world outside this container
# EXPOSE 80

# Define environment variable
#ENV NAME World

# Run app.py when the container launches
CMD ["python", “app.py"]
```

2.使用dockerfile创建一个docker镜像（命名为freiendlyhello）
go to the python project path and docker build ( python:test is the docker name)
> docker build -t friendlyhello .

This command is structured as follows:
* docker build is the command to build a Docker image from a Dockerfile
* -t takacsmark/alpine-smarter:1.0 defines the tag (hence -t) of the image, which will be basically the name of the image .
* please note the . (dot) at the end of the line. You need to specify the directory where docker build should be looking for a Dockerfile. Therefore . tells docker build to look for the file in the current directory.

3.查看docker镜像是否安装成功
> docker image ls

4.Starting the container
> docker run -it --rm --name my-running-app friendlyhello

https://www.yinyubo.cn/?p=234/mip 
