# emoji-renderer

![Version: 0.2.21](https://img.shields.io/badge/Version-0.2.21-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 1.4.19](https://img.shields.io/badge/AppVersion-1.4.19-informational?style=flat-square)

A Helm chart for the Emoji Renderer Service - Misskey Custom Emoji image generation microservice

## Source Code

* <https://github.com/Soli0222/emoji-renderer>

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{}` |  |
| automountServiceAccountToken | bool | `false` |  |
| config.defaultFontId | string | `"notosansjp_regular"` |  |
| config.fontDirectory | string | `"./assets/fonts"` |  |
| config.logLevel | string | `"INFO"` |  |
| config.maxImageSizeKb | string | `"1024"` |  |
| config.maxTextLength | string | `"20"` |  |
| containerPort | int | `8109` |  |
| extraEnv | list | `[]` |  |
| fullnameOverride | string | `""` |  |
| image.pullPolicy | string | `"IfNotPresent"` |  |
| image.repository | string | `"ghcr.io/soli0222/emoji-renderer"` |  |
| image.tag | string | `""` |  |
| imagePullSecrets | list | `[]` |  |
| ingress.annotations | object | `{}` |  |
| ingress.className | string | `""` |  |
| ingress.enabled | bool | `false` |  |
| ingress.hosts[0].host | string | `"emoji-renderer.example.tld"` |  |
| ingress.hosts[0].paths[0].path | string | `"/"` |  |
| ingress.hosts[0].paths[0].pathType | string | `"ImplementationSpecific"` |  |
| ingress.tls | list | `[]` |  |
| livenessProbe.failureThreshold | int | `3` |  |
| livenessProbe.httpGet.path | string | `"/health"` |  |
| livenessProbe.httpGet.port | string | `"http"` |  |
| livenessProbe.initialDelaySeconds | int | `10` |  |
| livenessProbe.periodSeconds | int | `10` |  |
| livenessProbe.timeoutSeconds | int | `5` |  |
| metricsPort | int | `9109` |  |
| metricsService.enabled | bool | `true` |  |
| metricsService.port | int | `9109` |  |
| metricsService.type | string | `"ClusterIP"` |  |
| monitoring.prometheusRule.additionalRules | list | `[]` |  |
| monitoring.prometheusRule.annotations | object | `{}` |  |
| monitoring.prometheusRule.enabled | bool | `false` |  |
| monitoring.prometheusRule.labels | object | `{}` |  |
| monitoring.prometheusRule.namespace | string | `""` |  |
| monitoring.prometheusRule.rules.errorRate.enabled | bool | `true` |  |
| monitoring.prometheusRule.rules.errorRate.for | string | `"5m"` |  |
| monitoring.prometheusRule.rules.errorRate.severity | string | `"warning"` |  |
| monitoring.prometheusRule.rules.errorRate.threshold | int | `5` |  |
| monitoring.prometheusRule.rules.serviceDown.enabled | bool | `true` |  |
| monitoring.prometheusRule.rules.serviceDown.for | string | `"5m"` |  |
| monitoring.prometheusRule.rules.serviceDown.severity | string | `"critical"` |  |
| monitoring.prometheusRule.rules.slowRender.enabled | bool | `true` |  |
| monitoring.prometheusRule.rules.slowRender.for | string | `"5m"` |  |
| monitoring.prometheusRule.rules.slowRender.severity | string | `"warning"` |  |
| monitoring.prometheusRule.rules.slowRender.threshold | int | `5` |  |
| monitoring.serviceMonitor.annotations | object | `{}` |  |
| monitoring.serviceMonitor.enabled | bool | `false` |  |
| monitoring.serviceMonitor.interval | string | `"30s"` |  |
| monitoring.serviceMonitor.jobLabel | string | `""` |  |
| monitoring.serviceMonitor.labels | object | `{}` |  |
| monitoring.serviceMonitor.metricRelabelings | list | `[]` |  |
| monitoring.serviceMonitor.namespace | string | `""` |  |
| monitoring.serviceMonitor.path | string | `"/metrics"` |  |
| monitoring.serviceMonitor.relabelings | list | `[]` |  |
| monitoring.serviceMonitor.scrapeTimeout | string | `"10s"` |  |
| monitoring.serviceMonitor.selector | object | `{}` |  |
| nameOverride | string | `""` |  |
| nodeSelector | object | `{}` |  |
| podAnnotations | object | `{}` |  |
| podLabels | object | `{}` |  |
| podSecurityContext.runAsGroup | int | `1000` |  |
| podSecurityContext.runAsNonRoot | bool | `true` |  |
| podSecurityContext.runAsUser | int | `1000` |  |
| podSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` |  |
| readinessProbe.failureThreshold | int | `3` |  |
| readinessProbe.httpGet.path | string | `"/health"` |  |
| readinessProbe.httpGet.port | string | `"http"` |  |
| readinessProbe.initialDelaySeconds | int | `5` |  |
| readinessProbe.periodSeconds | int | `5` |  |
| readinessProbe.timeoutSeconds | int | `3` |  |
| replicaCount | int | `1` |  |
| resources | object | `{}` |  |
| securityContext.allowPrivilegeEscalation | bool | `false` |  |
| securityContext.capabilities.drop[0] | string | `"ALL"` |  |
| securityContext.readOnlyRootFilesystem | bool | `true` |  |
| service.port | int | `8109` |  |
| service.type | string | `"ClusterIP"` |  |
| serviceAccount.annotations | object | `{}` |  |
| serviceAccount.create | bool | `true` |  |
| serviceAccount.name | string | `""` |  |
| tolerations | list | `[]` |  |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
