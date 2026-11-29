# Benchmark de latence — german-credit, modèle v10

1000 appels par backend, après 10 appels de chauffe · x86_64 · Python 3.12.15

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 9.571 | 26.890 | 48.065 |
| onnx_python | 0.183 | 0.439 | 0.799 |
| onnx_batch_100 | 0.912 | 2.443 | 4.124 |

Accélération ONNX vs scikit-learn (P50, 1 ligne) : x52.2
