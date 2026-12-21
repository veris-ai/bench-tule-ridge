FROM ghcr.io/veris-ai/bench-tule-ridge/bundle@sha256:d1715d2c74142618959290ff37c86fe27357290530f9bb6f6f93c1971486e0da
COPY baseline/ /baseline/
COPY blobs/ /veris/blobs/
ENV VERIS_BLOB_REMOTE=file:///veris/blobs \
    VERIS_ENVIRONMENT_ID=sg8x7lwr6360zbbkwgk6ydes1 \
    VERIS_BUNDLE_SERVICES=google-calendar:6200,google-drive:6201,google-gmail:6202,google-identity:6203,xero:6204 \
    SANDBOX_ID=world \
    VERIS_DATA_PLANE_CONTROL=off \
    VERIS_CONTROL_SPLIT=on \
    VERIS_CONTROL_HOST=127.0.0.1 \
    VERIS_SANDBOX_SECRET=f53135dc67a3cbe418a0f803e1c9fb88f56c10b3ad419cfa2cd962dc043e480b \
    GOOGLE_IDENTITY_BASE=http://127.0.0.1:6203
# Added by the Veris Bench Harbor exporter.
COPY harbor_collect.py /veris/harbor_collect.py
ENV VERIS_WORLD_START="2026-11-02T17:00:00Z"
