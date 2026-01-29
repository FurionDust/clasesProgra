
#docker build -f ./Dockerfile -t llama-base .
FROM ubuntu:25.10
ENV LANGUAGE='en_US:en'

RUN apt update -y
RUN apt install wget llama.cpp -y

RUN mkdir /models

COPY ./Meta-Llama-3.1-8B-Instruct-IQ2_M.gguf /models

# RUN llama-server -m /models/Meta-Llama-3.1-8B-Instruct-IQ2_M.gguf