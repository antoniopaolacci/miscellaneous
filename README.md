# miscellaneous
Miscellaneous (things, junk): refers to a varied collection of unrelated, often low-value items that don't fit into a specific category.


## CURL
```
curl -s -i expense-deployments-health.apps.lab.example.com/expenses

-s hides the progress bar so the output stays clean (--silent)
-i full HTTP response headers along with the status code and then body  (--include)
```

```
HTTP/1.1 200 OK
content-type: application/json
content-length: 368
set-cookie: 561c87af96abd298f3de66b55aacf43c=6edbcf95e0ae1bf753cd62ae19f2d46d; path=/; HttpOnly

[{"uuid":"ae709136-2465-4315-ba67-d9e3024e15a0","name":"OpenShift for Developers, Second Edition","creationDate":"2026-12-09T14:37:27.558201825","paymentMethod":"DEBIT_CARD","amount":15.00},{"uuid":"49b1d07b-4abd-4a67-bb87-558c69d0d3ff","name":"Quarkus for Spring Developers","creationDate":"2026-12-09T14:37:27.557587598","paymentMethod":"DEBIT_CARD","amount":10.00}]
```

```
curl -s -w "%{stderr}HTTP Status: %{http_code}\n" expense-deployments-health.apps.lab.example.com/expenses | jq

-s hides the progress bar
-w "\nHTTP Status: %{http_code}\n" print the HTTP status code (500, 200, 404, ...) on a new line

jq reads and beautify the valid JSON

```

```
HTTP Status: 200
[
  {
    "uuid": "ae709136-2465-4315-ba67-d9e3024e15a0",
    "name": "OpenShift for Developers, Second Edition",
    "creationDate": "2026-12-09T14:37:27.558201825",
    "paymentMethod": "DEBIT_CARD",
    "amount": 15.00
  },
  {
    "uuid": "49b1d07b-4abd-4a67-bb87-558c69d0d3ff",
    "name": "Quarkus for Spring Developers",
    "creationDate": "2026-12-09T14:37:27.557587598",
    "paymentMethod": "DEBIT_CARD",
    "amount": 10.00
  }
]
```

---

## Identify Which Process Is Blocking a File in Windows Using Process Explorer

Process Explorer is a _free_ tool from **Microsoft Sysinternals**:

You can acquire Process Explorer using the following WingGet command from command line prompt:

```
Winget install Microsoft.Sysinternals.ProcessExplorer
```

```
In Process Explorer, Go to **Find > Find Handle or DLL**.
```

```
Type part of the file or folder name and click Search.
```

The tool will list all processes currently using the file. Click an entry to highlight the process in the main window.
You can _right-click_ the handle and select **Close Handle** to release the file (use with caution).

---

## Syntax for while loop in Bash cli

```
root@ubuntu24:~# > while true
> do
> curl -k -X 'POST' 'https://localhost:8443/api/encrypt' -H 'accept: application/json' -H 'Content-Type: application/json' -d '{ "value": "ABCDEF" }'
> sleep 10
> done
```

## Trovare le CARTELLE più grandi _in un path_

```
du -h --max-depth=1 . 2>/dev/null | sort -hr | head -20

OUTPUT
20G     .
9.6G    ./var
4.4G    ./usr
3.1G    ./root
1.7G    ./snap
718M    ./opt
144M    ./boot
19M     ./run
6.7M    ./etc
176K    ./tmp
84K     ./dev
16K     ./lost+found
4.0K    ./srv
4.0K    ./sbin.usr-is-merged
4.0K    ./mnt
4.0K    ./media
4.0K    ./lib.usr-is-merged
4.0K    ./home
4.0K    ./bin.usr-is-merged
0       ./sys
```


## Trovare i FILE più grandi _in un path_
Puoi forzare il comando sort a usare esclusivamente la memoria RAM anziché il disco per gestire l'ordinamento. Essendo il disco pieno: _No space left on device_ 

```
du -sh * | sort -h -S 50% --temporary-directory=/dev/shm 

OUTPUT
724K    kern.log.3.gz
800K    ufw.log.2.gz
828K    kern.log.2.gz
864K    ufw.log.4.gz
872K    syslog.3.gz
908K    kern.log.4.gz
916K    cloud-init.log
1.1M    syslog.4.gz
1.2M    syslog.2.gz
1.3M    ufw.log
1.4M    kern.log
2.6M    auth.log.2.gz
3.2M    auth.log.4.gz
3.3M    auth.log.3.gz
3.8M    nginx
5.5M    ufw.log.1
5.7M    kern.log.1
11M     btmp
12M     auth.log
17M     letsencrypt
20M     auth.log.1
49M     journal
54M     mysql
102M    btmp.1
```

## LINUX - cercare un testo in più file e directory - grep

 - -r Reads all files under each directory, recursively.
 - -n Prints the line number prefixing each line of output.
 - . Represents the current directory (you can replace this with a specific path /user/apaolacci)

```
[student@workstation]$ grep -rn "basic-user-pass" .

./basic-user-pass.yaml:5:  name: basic-user-pass
```
## visualizzare n-linee dopo un match di ricerca - grep

```
[student@workstation]$ grep -A4 "limits" .

Limits:
  cpu:     200m
  memory:  256Mi

```

## Eclipse and node_modules folder

Una delle impostazioni che consentono di risparmiare tempo e risorse computazionali, configurabile nei _settings_ di Eclipse, consiste nel limitare la ricerca di file al solo codice sorgente, escludendo le cartelle contenenti molti file (es: node_modules di framework moderni basati su javascript).

1. On the Eclipse File Explorer, right-click on the folder that you want to exclude and choose "Properties".
   On the "Resource" screen, mark a folder Derived. The derived folder is excluded from the search by default.

3. On the Eclipse File Explorer:
   (1) select the project -> Properties -> Resource Filters.
   (2) Click Add,
   (3) choose "Exclude All" filter type,
   (3) choose applies to "Folders" and checkmark "All Children (recursive)", and 
   (4) give name (or pattern) of the folder to exclude.

![image](https://github.com/antoniopaolacci/miscellaneous/blob/main/img/node_modules.png)

## ~TILDE un metodo universale (unix, windows) per inserirla

```
Tenere premuto Alt e digita 126 sul tastierino numerico
```

## Openshift, come chiedere la definizione (spiegazione) di una risorsa Kubernetes Vanilla oppure una custom resources di Openshift 

```
oc explain Pod

Pod is a collection of containers that can run on a host. This resource is
    created by clients and scheduled onto hosts.

oc explain Service
oc explain BuildConfig
```

## Openshift, come esportare su file (generando il manifest yaml) di una risorsa installata all'interno del cluster

```
oc get deployment/mysql-db -o yaml

Viene effettuato l'output su console del manifest yaml della risorsa, dello status etcd, degli identificativi e marche temporali.  
Per esportare il manifesto YAML "pulito" di una risorsa su OpenShift/Kubernetes senza lo status (e senza i metadati generati automaticamente dal cluster come uid, resourceVersion, creationTimestamp e managedFields)

oc get deployment/mysql-db -o yaml | yq 'del(.status, .metadata.uid, .metadata.resourceVersion, .metadata.creationTimestamp, .metadata.managedFields)'
```

## Openshift, get the project events to find the issue.

```
oc get events \
--sort-by=metadata.creationTimestamp --field-selector type=Warning

100s        Warning   FailedCreate   replicaset/expense-5c478d5b9f   Error creating: pods "expense-5c478d5b9f-7ck84" is forbidden: exceeded quota: deployments-health, requested: requests.memory=200Mi, used: requests.memory=400Mi, limited: requests.memory=570Mi
```
