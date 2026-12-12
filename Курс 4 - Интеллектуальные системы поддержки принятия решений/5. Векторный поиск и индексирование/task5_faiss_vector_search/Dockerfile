FROM jupyter/datascience-notebook

USER root
RUN pip install \
    sentence-transformers \
    beautifulsoup4 \
    requests \
    faiss-cpu
USER ${NB_UID}
