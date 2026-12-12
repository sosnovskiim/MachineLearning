FROM quay.io/jupyter/scipy-notebook

USER root
RUN pip install --no-cache-dir \
    openai \
    sentence-transformers \
    faiss-cpu
USER ${NB_UID}
