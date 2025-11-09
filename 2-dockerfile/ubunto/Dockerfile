

## V. Ubuntu (ambiente base Linux)

📌 `02-dockerfile/ubuntu/Dockerfile`

#$ ```dockerfile

FROM ubuntu:22.04

RUN apt update && apt install -y \
    curl wget git python3 pip \
    && apt clean

WORKDIR /workspace

CMD ["/bin/bash"]
