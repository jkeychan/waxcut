FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:1947f3209728b76f2fdc47c51ced3a7655ad4f8fe084130693de7b18548d1a13
RUN pip3 install atheris==3.0.0
COPY . $SRC/waxcut
COPY .clusterfuzzlite/build.sh $SRC/
WORKDIR $SRC/waxcut
