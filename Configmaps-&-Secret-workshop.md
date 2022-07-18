
### Configmap
***

Создаем директорию для configmap и переходим в нее
```
mkdir configmap
cd configmap
```

#### configmap --from-env-file

Создаем файл app-env-file.properties, содержащий переменные окружения  
```
cat <<EOF | tee app-env-file.properties
database-name=example-db
database-port=3306
debug="true"
EOF
```

Создаем configmap из env-file (--from-env-file)
```
kubectl create configmap app-config-env-file --from-env-file=app-env-file.properties
```

Проверяем, создан ли configmap
```
kubectl get cm
```

Проверяем содержимое configmap
```
kubectl get cm app-config-env-file -o yaml
```
***

#### configmap --from-file

Создаем файл app.properties 
```
cat <<EOF | tee app.properties
database-name=example-db
database-port=3306
debug="true"
EOF
```
#### Создаем configmap из файла (--from-file)
```
kubectl create configmap app-config-file --from-file=app.properties
```
Проверяем, создан ли configmap
```
kubectl get cm
```

Проверяем содержимое configmap
```
kubectl get cm app-config-file -o yaml
```
***
#### Создаем configmap из файлов, в директории
```
cd ..
ls -lh configmap/
kubectl create configmap app-config-file-dir --from-file=configmap
```
Проверяем, создан ли configmap
```
kubectl get cm
```

Проверяем содержимое configmap
```
kubectl get cm app-config-file-dir -o yaml
```
***
#### Создание configmap из данных в командной строке
```
kubectl create configmap app-config-literal --from-literal=var1=value1 --from-literal=var2.dev=value2
```
Проверяем, создан ли configmap
```
kubectl get cm
```
Проверяем содержимое configmap
```
kubectl get cm app-config-literal -o yaml
```
***

#### Immutable configmap  
Возваращаемся в директорию configmap и создаем файл immutable-cofigmap.yaml 
```
cd configmap
cat <<EOF | tee immutable-cofigmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config-immutable
data:
  db_host: "https://database.example.com"
  db_pass: "example_pass"
  db_name: "example_db_name"
immutable: true
EOF
```
Создаем configmap из файла
```
kubectl apply -f immutable-cofigmap.yaml
```
Проверяем, создан ли configmap
```
kubectl get cm
```
Проверяем содержимое configmap
```
kubectl get cm app-config-immutable -o yaml
```
Пробуем отредактировать configmap
```
kubectl edit cm app-config-immutable
```
***

#### Используем configmap в качестве источника переменных окружения в pod  
Создаем pod, подключаем все содержимое configmap, в контейнере будет выполнено `command:  ["/bin/sh", "-c", "env"]` 
```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/configmaps-secrets/demo-configmap-pod-1.yaml
```
Смотрим лог pod`а
```
kubectl logs -f demo-cm-env-pod-1
```
Создаем pod, прокидываем из configmap только ключ database-name, в контейнере будет выполнено `command:  ["/bin/sh", "-c", "env"]`
```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/configmaps-secrets/demo-configmap-pod-2.yaml
```
Смотрим лог pod`а
```
kubectl logs -f demo-cm-env-pod-2
```
***

#### Используем значения из configmap в cli
Создаем configmap
```
kubectl create configmap app-config-cmd --from-literal=default_command=date
```
Проверяем содержимое configmap app-config-cmd
```
kubectl get cm app-config-cmd -o yaml
```
Создаем pod, в контейнере будет выполнено `command: ["/bin/sh", "-c", "$(STARTUP_COMMAND)"]`
```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/configmaps-secrets/demo-configmap-pod-4.yaml
```
Смотрим лог pod`а
```
kubectl logs -f demo-cm-env-pod-4
```
***
#### Используем configmap в качестве Volume
Создаем configmap
```
kubectl create configmap app-config-volume --from-literal=var1=value1 --from-literal=var2=value2
```
Проверяем содержимое configmap app-config-volume
```
kubectl get cm app-config-volume -o yaml
```
Создаем pods
```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/configmaps-secrets/demo-configmap-pod-5.yaml
```
Смотрим логи pod`s
```
kubectl logs -f demo-cm-env-pod-5
kubectl logs -f demo-cm-env-pod-5-2

```
***

#### Смотрим на поведение pod, в случае изменений configmap
Создаем configmap
```
kubectl create configmap app-config-volume-2 --from-literal=var1=value1 --from-literal=var2=value2
```
Проверяем содержимое configmap app-config-volume
```
kubectl get cm app-config-volume-2 -o yaml
```
Создаем pods
```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/configmaps-secrets/demo-configmap-pod-6.yaml
```
Заходим в shell контейнера
```
kubectl exec -it demo-cm-env-pod-6 -- sh
ls -lh /etc/config/
cat etc/config/var1
cat etc/config/var2
```
Выходим из контейнера и правим configmap, проверяем его содержимое и заходим в shell контейнера
```
kubectl edit cm app-config-volume-2
kubectl get cm app-config-volume-2 -o yaml
kubectl exec -it demo-cm-env-pod-6 -- sh
```
Проверяем изменения
```
ls -lh /etc/config/
cat etc/config/var1
cat etc/config/var2
cat etc/config/var3
```
#### Монтирование с subPath
Заходим в контейнер и смотрим содержимое /etc/config, изменяем configmap и проверяем еще раз
```
kubectl exec -it demo-cm-env-pod-6-2 -- sh
ls -lh /etc/config
cat /etc/config
kubectl edit cm app-config-volume-2
kubectl exec -it demo-cm-env-pod-6-2 -- sh
ls -lh /etc/config
cat /etc/config
```

#### Проверяем поведение pod при отсутствующем configmap и опции `optional`  
Создаем pods, в одном `optional: true`, в другом `optional: false`  
```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/configmaps-secrets/demo-configmap-pod-3.yaml
```
Проверяем их состояние  
```
kubectl get po -n default
```

***
### Secrets
#### IngressNginx + basic-auth + ssl + Secret
Закрываем веб приложение c помощью "Basic" HTTP authentication

Создаем файл, с логином / паролем. Имя файла должно быть именно auth:
```
htpasswd -c auth foo
```
Создаем из этого файла Secret:
```
kubectl create secret generic basic-auth --from-file=auth
```
Генерируем самоподписанный сертификат
```
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout nginx-selfsigned.key -out nginx-selfsigned.crt -subj "/CN=foo.bar.com/O=foo.bar.com" -addext "subjectAltName = DNS:foo.bar.com"
```
Создаем из него секрет
```
kubectl create secret tls foo-secret --key nginx-selfsigned.key --cert nginx-selfsigned.crt
```
Применяем манифест
```
kubectl apply -f https://raw.githubusercontent.com/neotkm/k8s-workshop/main/configmaps-secrets/demo-ingress-basic-auth-ssl.yaml
```
Запускаем pod, из которого будем проводить проверку работы авторизации и ssl
```
kubectl run  tmp-shell --rm -i --tty --image nicolaka/netshoot -- /bin/bash
export ip=`curl -s ifconfig.io`
curl demo-ingress-basic-auth.default.svc.cluster.local
curl -k  https://$ip/ -H 'Host: foo.bar.com' -u 'foo:qweasdzxc'
curl -v -k -u 'foo:qweasdzxc' --resolve foo.bar.com:443:$ip https://foo.bar.com
```
Посмотреть что происходит в ingress
```
kubectl logs -f -n ingress-nginx  -l app.kubernetes.io/name=ingress-nginx
```

