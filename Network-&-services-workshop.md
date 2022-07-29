### 1. Сервисы: Without Selector / Selector
### 2. Сервисы: Multiport
### 3. Сервисы: СlusterIP
### 4. Сервисы: NodePort
### 5. Сервисы: LoadBalancer
### 6. Сервисы: ExternalName
### 7. Сервисы: Headless
### 8. Сервисы: External IPs
### 9. Сервисы: Ingress + Health Check



--
### Сервисы: Without Selector / Selector

```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-svc-without-selectors.yaml
kubectl get svc
kubectl get ep 
kubectl get po -o wide
kubectl delete -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-svc-without-selectors.yaml
```

```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-svc-with-selectors.yaml
kubectl get svc
kubectl get ep
kubectl get po -o wide
kubectl delete -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-svc-with-selectors.yaml
```

--
### Сервисы: Multiport

```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-svc-multi-port.yaml
kubectl get svc
kubectl get ep 
kubectl delete -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-svc-multi-port.yaml
```

--
### Сервисы: СlusterIP

```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-svc-cluster-ip.yaml
kubectl get svc
kubectl get ep
kubectl delete -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-svc-cluster-ip.yaml
```

--
### Сервисы: NodePort
```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-svc-node-port.yaml
kubectl get svc
kubectl get ep
kubectl delete -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-svc-node-port.yaml
```

--
### Сервисы: LoadBalancer
```
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: MyApp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 9376
  clusterIP: 10.96.0.111
  type: LoadBalancer
status:
  loadBalancer:
    ingress:
    - ip: 192.0.2.127
```

--
### Сервисы: ExternalName
```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-svc-external-name.yaml
kubectl get svc
kubectl get ep
kubectl delete -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-svc-external-name.yaml
```

--
### Сервисы: Headless
```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-svc-headless-with-selector.yaml
kubectl get svc 
kubectl get ep 
kubectl delete -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-svc-headless-with-selector.yaml
```

--
### Сервисы: External IPs
```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-svc-external-ips.yaml
kubectl get svc
kubectl get ep
kubectl delete -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-svc-external-ips.yaml
```

--
### Сервисы: Ingress + Health Check

В этой части занятия используется контейнер "neotkm/pod-healthcheck" с приложением-вебсервисом, которое:
* принимает по http на порту 8080 запросы "/ws/live" и "/ws/ready" и так может сигнализировать о том что контейнер жив и/или готов (отвечая кодом 200) или не готов/не жив
* принимает по http на порту 8080 запросы, переключающие эти его состояния: "/ws/unsetready", "/ws/setready", "/ws/unsetlive", "/ws/setlive"

Таким образом, на первые два запроса мы можем нацелить livenessProbe и readinessProbe, а через остальные - управлять на лету состоянием контейнеров и проверять как k8s реагирует на успех или провал проверок

```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-ingress.yaml
kubectl get svc
kubectl get ep
kubectl get ing
```
Используем для управления контейнерами в поде контейнер netshoot (https://github.com/nicolaka/netshoot). Запускаем в нём консоль и выясняем внешний адрес кластера, чтобы отправлять на него запросы.
```
kubectl run  tmp-shell --rm -i --tty --image nicolaka/netshoot -- /bin/bash
export ip=`curl -s ifconfig.io`
echo $ip
```
Курлим адрес /ws/unsetready и переключаем один из контейнеров в режим не готовности (приложение в нём перестанет одавать код 200 по запросу /ws/ready, прописанному в livenessProbe)
```
curl -v http://$ip/ws/unsetready -H 'Host: example.com'
```
Видим что k8s убирает адрес одного контейнера из энпоинтов:
```
kubectl get ep
```
Видим что один из контейнеров перешел в not ready (обращаем внимание на его адрес)
```
kubectl get po -o wide
```
При этом он продолжает проходить проверку livenessProbe - k8s успешно открывает url "/ws/live" напрямую по адресу пода, и поэтому не перезапускает контейнер. Попробуем вернуть контейнер в состояние ready. Он убран из эндпоинтов и теперь к нему по http://$ip/ не достучаться. Но можно достучаться напрямую к поду по порту 8080:
```
curl -v http://<ip адрес пода>:8080/ws/live
```
Курлим запрос, возвращающий приложение в режим готовности.
```
curl -v http://<ip адрес пода>:8080/ws/setready
```
Видим что контейнер перешел в ready и k8s добавил его адрес в энпоинты:
```
kubectl get ep
kubectl get po -o wide
```

Убиваем приложение
```
curl -v http://$ip/ws/unsetlive -H 'Host: example.com'
```
Смотрим на поды, видим что проверка сработала и контейнер перезапускается
```
kubectl get po -o wide -w
```

Удаляем всё
```
kubectl delete -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-ingress.yaml
```

***

Ingress на несколько бэков
```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-ingress-2.yaml
kubectl get svc
kubectl get ep
kubectl get ing
kubectl describe ing demo-ingress-app-2
```

Запускаем netshoot и курлим из него
```
kubectl run  tmp-shell --rm -i --tty --image nicolaka/netshoot -- /bin/bash
export ip=`curl -s ifconfig.io`
echo $ip
curl -v http://$ip/coffee -H 'Host: example.com'
curl -v http://$ip/tea -H 'Host: example.com'

```
Удаляем всё
```
kubectl delete -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/network-service/demo-ingress-2.yaml
```
