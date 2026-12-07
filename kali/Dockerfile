FROM kalilinux/kali-rolling

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
      nmap nikto sqlmap hydra gobuster whatweb \
      curl wget iputils-ping dnsutils netcat-traditional \
      ca-certificates python3 \
    && rm -rf /var/lib/apt/lists/*
# The demos use the tiny wordlist in /loot/passwords.txt. The full `wordlists`
# package is multi-hundred-MB and is deliberately not installed.

WORKDIR /loot
CMD ["/bin/bash"]
