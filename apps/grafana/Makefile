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

# The Prometheus Operator CRDs are not bundled with the k8s-monitoring chart since v4
prometheus_crds_chart := prometheus-operator-crds
prometheus_crds_url := https://prometheus-community.github.io/helm-charts
# renovate: datasource=helm depName=prometheus-operator-crds registryUrl=https://prometheus-community.github.io/helm-charts
prometheus_crds_version := 28.0.1

# Run all tasks
all: crds.yaml manifests

# Generate CRDs with helm
crds.yaml: $(release) $(source)
	helm show crds $(chart) --repo $(url) --version $(version) > $@
	helm template $(prometheus_crds_chart) $(prometheus_crds_chart) --repo $(prometheus_crds_url) --version $(prometheus_crds_version) --namespace $(namespace) \
	  --set crds.alertmanagerconfigs.enabled=false \
		--set crds.alertmanagers.enabled=false \
		--set crds.prometheusagents.enabled=false \
		--set crds.prometheuses.enabled=false \
		--set crds.prometheusrules.enabled=false \
		--set crds.scrapeconfigs.enabled=false \
		--set crds.thanosrulers.enabled=false \
	| yq 'select(.kind == "CustomResourceDefinition")' >> $@

# Render template with helm (filtering away noisy annotations when diffing)
manifests: $(release) $(source)
	mkdir -p manifests
	rm -rf manifests/*
	helm template $(name) $(chart) --repo $(url) --version $(version) --namespace $(namespace) --skip-crds -f <(echo "$$($(values))") | grep -vE "helm.sh/chart|app.kubernetes.io/version" | yq 'select(. != null)' | yq -s '"manifests/" + .kind + "-" + .metadata.name'
	rm -rf manifests/CustomResourceDefinition-*

.PHONY: all manifests crds.yaml