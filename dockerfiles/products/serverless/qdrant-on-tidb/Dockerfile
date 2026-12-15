FROM public.ecr.aws/amazonlinux/amazonlinux:2023.12.20261215.0@sha256:e21d9648cbc2158506b0f7568656266afcdc76d9cc2d122b4161ac5f3c549f89
RUN yum install -y openssl && yum clean all
WORKDIR /qdrant-on-tidb
COPY serving-service qdrant-api ctl ./
