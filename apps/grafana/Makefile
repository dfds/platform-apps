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

# Prometheus Operator CRDs (no longer bundled with the k8s-monitoring chart)
prometheus_crds_repo := https://prometheus-community.github.io/helm-charts
prometheus_crds_chart := prometheus-operator-crds
# renovate: datasource=helm depName=prometheus-operator-crds registryUrl=https://prometheus-community.github.io/helm-charts
prometheus_crds_version := 33.0.2

# Run all tasks
all: crds.yaml manifests

# Generate CRDs with helm (chart CRDs + Prometheus Operator CRDs)
crds.yaml: $(release) $(source)
	{ \
		helm show crds $(chart) --repo $(url) --version $(version); \
		echo "---"; \
		helm template $(name) $(chart) --repo $(url) --version $(version) --namespace $(namespace) -f <(echo "$$($(values))"); \
		echo "---"; \
		helm template $(prometheus_crds_chart) $(prometheus_crds_chart) --repo $(prometheus_crds_repo) --version $(prometheus_crds_version) --namespace $(namespace) \
			--set crds.alertmanagerconfigs.enabled=false \
			--set crds.alertmanagers.enabled=false \
			--set crds.prometheusagents.enabled=false \
			--set crds.prometheuses.enabled=false \
			--set crds.prometheusrules.enabled=false \
			--set crds.scrapeconfigs.enabled=false \
			--set crds.thanosrulers.enabled=false; \
	} | yq 'select(.kind == "CustomResourceDefinition") | ... comments = ""' > $@

# Render template with helm (filtering away noisy annotations when diffing)
# Trailing whitespace and blank lines are stripped because their amount differs between helm versions, which flips yq between literal (|) and quoted string output
manifests: $(release) $(source)
	mkdir -p manifests
	rm -rf manifests/*
	helm template $(name) $(chart) --repo $(url) --version $(version) --namespace $(namespace) --skip-crds -f <(echo "$$($(values))") | grep -vE "helm.sh/chart|app.kubernetes.io/version" | sed -E -e 's/[[:space:]]+$$//' -e '/^$$/d' | yq 'select(. != null)' | yq -s '"manifests/" + .kind + "-" + .metadata.name'
	rm -rf manifests/CustomResourceDefinition-*

.PHONY: all manifests crds.yaml