FROM python:3.12-slim AS build
WORKDIR /app

COPY requirements.txt ./
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

COPY . .

FROM gcr.io/distroless/python3-debian12:nonroot
WORKDIR /app
COPY --from=build /install /usr/local
COPY --from=build /app /app
USER nonroot:nonroot
ENTRYPOINT ["python", "app.py"]
