# Управление сетевыми политиками Kubernetes

## 📋 Полный список команд для управления сетевыми политиками

### 🚀 Основные операции

```bash
# Применить политики из файла
kubectl apply -f network-policies.yaml

# Просмотреть все сетевые политики
kubectl get networkpolicies --all-namespaces

# Детальная информация о политиках
kubectl describe networkpolicy api-allow -n default
kubectl describe networkpolicy admin-api-allow -n default
```
