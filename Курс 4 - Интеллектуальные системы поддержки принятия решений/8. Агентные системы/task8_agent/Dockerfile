FROM quay.io/jupyter/scipy-notebook

USER root
RUN pip install --no-cache-dir openai pymongo
USER ${NB_UID}
