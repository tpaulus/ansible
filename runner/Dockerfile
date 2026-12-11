# Build from the repository root: docker build -f runner/Dockerfile .
FROM python:3.15-slim-trixie

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates git openssh-client webhook \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt /opt/runner/requirements.txt
RUN pip install --no-cache-dir -r /opt/runner/requirements.txt \
    && ansible --version \
    && ansible-galaxy --version \
    && ansible-playbook --version \
    && useradd --uid 10001 --create-home runner

COPY requirements.yml /opt/ansible/requirements.yml
RUN ansible-galaxy role install -r /opt/ansible/requirements.yml --roles-path /opt/ansible/roles \
    && ANSIBLE_COLLECTIONS_PATH=/opt/ansible/collections \
        ansible-galaxy collection install -r /opt/ansible/requirements.yml \
        --collections-path /opt/ansible/collections \
    && rm -rf /root/.ansible

COPY runner/runner.py runner/hooks.json.tmpl runner/github_known_hosts /opt/runner/
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1 HOME=/work
USER 10001:10001
WORKDIR /work
ENTRYPOINT ["python", "/opt/runner/runner.py"]
