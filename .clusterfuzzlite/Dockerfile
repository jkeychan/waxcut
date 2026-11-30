FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:52748f7b66a0634eb8a9560322d30f57cbc638fee6a791eb771ae1d488f06ddc
RUN pip3 install atheris==3.0.0
COPY . $SRC/waxcut
COPY .clusterfuzzlite/build.sh $SRC/
WORKDIR $SRC/waxcut
