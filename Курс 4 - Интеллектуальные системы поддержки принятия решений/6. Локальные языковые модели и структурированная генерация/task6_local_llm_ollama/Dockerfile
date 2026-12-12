FROM quay.io/jupyter/scipy-notebook

USER root
RUN pip install \
    openai \
    httpx \
    python-dotenv
USER ${NB_UID}
