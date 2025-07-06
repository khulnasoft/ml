FROM python:3.8

RUN pip install --no-cache-dir best-of==0.8.5

COPY entrypoint.sh /entrypoint.sh

ENTRYPOINT ["/bin/sh", "/entrypoint.sh"]
