FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:62215c08c04ea0ecbcde2fce8ec7f841953914a6213d7c424613d94352f06195
RUN pip3 install atheris==3.0.0
COPY . $SRC/waxcut
COPY .clusterfuzzlite/build.sh $SRC/
WORKDIR $SRC/waxcut
