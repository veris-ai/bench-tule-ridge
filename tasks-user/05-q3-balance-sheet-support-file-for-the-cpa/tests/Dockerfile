FROM python:3.12-slim
RUN pip install --no-cache-dir anthropic==1.12.0
COPY . /tests/
RUN chmod +x /tests/test.sh
