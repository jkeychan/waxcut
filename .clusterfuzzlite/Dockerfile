FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:1acf413501a9ade1fcce38e141845912d816a63c5397a2fa50b279c211ef5151
RUN pip3 install atheris==3.0.0
COPY . $SRC/waxcut
COPY .clusterfuzzlite/build.sh $SRC/
WORKDIR $SRC/waxcut
