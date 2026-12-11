SHELL = /usr/bin/env bash

# Find HelmRelease and Source files
release := $(shell yq '. | select(.kind=="HelmRelease") | filename' *.yaml)
source := $(shell yq '. | select(.kind=="HelmRepository") | filename' *.yaml)

# Fetch data from HelmRepository and HelmRelease
name := $(shell yq '.metadata.name' $(release))
namespace := $(shell yq '.metadata.namespace' $(release))
version := $(shell yq '.spec.chart.spec.version' $(release))
chart := $(shell yq '.spec.chart.spec.chart' $(release))
values := yq '.spec.values' $(release)
url := $(shell yq '.spec.url' $(source))

# Run all tasks
all: crds.yaml prometheus_crds manifests

# Generate CRDs with helm
crds.yaml: $(release) $(source)
	helm show crds $(chart) --repo $(url) --version $(version) | yq 'select(.kind == "CustomResourceDefinition")' > $@

# Prometheus Operator CRDs have their own release, source and Makefile
prometheus_crds:
	$(MAKE) -C prometheus_crds

# Render template with helm
# Trailing whitespace and blank lines are stripped because their amount differs between helm versions, which flips yq between literal (|) and quoted string output
manifests: $(release) $(source)
	mkdir -p manifests
	rm -rf manifests/*
	helm template $(name) $(chart) --repo $(url) --version $(version) --namespace $(namespace) --skip-crds -f <(echo "$$($(values))") | grep -vE "helm.sh/chart|app.kubernetes.io/version" | yq -s '"manifests/" + .kind + "-" + .metadata.name'
	for f in manifests/ConfigMap-*.yml; do \
		yq -i '(.data[] | select(tag == "!!str" and test("\n"))) |= (sub("(?m)[ \t]+$$", "") | sub("\n{2,}", "\n")) | (.data[] | select(tag == "!!str" and test("\n"))) style="literal"' $$f; \
	done

.PHONY: all manifests crds.yaml prometheus_crds