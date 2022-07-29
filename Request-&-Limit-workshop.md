### Смотрим, как работают request и limit для RAM

Применяем манифест (под не выходит за рамки лимита), проверяем что поды поднялись и смотрим утилизацию:   
```
kubectl apply -f  https://raw.githubusercontent.com/neotkm/k8s-workshop/main/request-limit/memory-request-limit.yaml
kubectl get po
kubectl top pods
```

Применяем манифест (под выходит за рамки лимита), проверяем что поды поднялись и смотрим утилизацию:   
```
kubectl apply -f  https://raw.githubusercontent.com/neotkm/k8s-workshop/main/request-limit/memory-request-limit-2.yaml
kubectl get po
kubectl top pods
```

Изучаем поды с превышением лимита
```
kubectl logs memory-request-limit-2
kubectl describe po memory-request-limit-2-2
```

Применяем манифест (под запрашивает ресурсы больше чем есть в наличии), проверяем что поды поднялись и изучаем под:   
```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/request-limit/memory-request-limit-3.yaml
kubectl get po
kubectl describe po memory-request-limit-3
```

Удаляем поды
```
kubectl delete  po memory-request-limit memory-request-limit-2 memory-request-limit-2-2 memory-request-limit-3
```
***

### Смотрим, как работают request и limit с CPU

Применяем манифест, проверяем что поды поднялись:   
```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/request-limit/cpu-request-limit.yaml
kubectl get po
```

Смотрим утилизацию CPU, несколько раз выполняя 
```
kubectl top pods
```

Удаляем под cpu-request-limit-3 и опять смотрим на утилизацию CPU
```
kubectl delete po cpu-request-limit-3
kubectl top pods
```

Удаляем поды
```
kubectl delete cpu-request-limit cpu-request-limit-2
```
