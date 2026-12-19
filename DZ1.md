# ДЗ 1

## Задание 1

```text
NAME                   IMAGE                                                   COMMAND                  SERVICE       CREATED          STATUS                    PORTS
artifactory            releases-docker.jfrog.io/jfrog/artifactory-oss:latest   "/usr/local/bin/fips…"   artifactory   11 minutes ago   Up 11 minutes (healthy)   0.0.0.0:8081-8082->8081-8082/tcp, [::]:8081-8082->8081-8082/tcp
artifactory-postgres   postgres:16-alpine                                      "docker-entrypoint.s…"   postgres      11 minutes ago   Up 11 minutes (healthy)   5432/tcp
```

## Задание 2

```text
HTTP/1.1 200 OK
Content-Length: 1422
Content-Type: application/json; charset=utf-8
Date: Sat, 19 Dec 2026 09:37:07 GMT
X-Jfrog-Node-Id: 59aed4d0fe60
X-Jfrog-Service-Id: jfrou@01ma6sz288ftn9pjwbxr6he4sm

{
	"router": {
		"node_id": "59aed4d0fe60",
		"state": "HEALTHY",
		"message": "OK",
		"required_service_types": [
			"jfrt",
			"jfac",
			"jfmd",
			"jffe",
			"jfob",
			"jfcfg",
			"jfevt",
			"jftpl",
			"jfbus"
		]
	},
	"services": [
		{
			"service_id": "jfac@01ma6sz2ctvgzz0xhntwdy11r7",
			"node_id": "59aed4d0fe60",
			"state": "HEALTHY",
			"message": "OK"
		},
		{
			"service_id": "jfbus@01ma6syyfgfmbc0xyq45wy1mkf",
			"node_id": "59aed4d0fe60",
			"state": "HEALTHY",
			"message": "OK"
		},
		{
			"service_id": "jfcfg@01ma6sz2ctvgzz0xhntwdy11r7",
			"node_id": "59aed4d0fe60",
			"state": "HEALTHY",
			"message": "OK"
		},
		{
			"service_id": "jfevt@01ma6sz2ctvgzz0xhntwdy11r7",
			"node_id": "59aed4d0fe60",
			"state": "HEALTHY",
			"message": "OK"
		},
		{
			"service_id": "jffe@01ma6sz2ctvgzz0xhntwdy11r7",
			"node_id": "59aed4d0fe60",
			"state": "HEALTHY",
			"message": "OK"
		},
		{
			"service_id": "jfmd@01ma6sz3g8dt2j1wj0qrawfeg7",
			"node_id": "59aed4d0fe60",
			"state": "HEALTHY",
			"message": "OK"
		},
		{
			"service_id": "jfob@01ma6syyfgfmbc0xyq45wy1mkf",
			"node_id": "59aed4d0fe60",
			"state": "HEALTHY",
			"message": "OK"
		},
		{
			"service_id": "jfrt@01ma6sz57x4rrd0v60ky5m1ty5",
			"node_id": "59aed4d0fe60",
			"state": "HEALTHY",
			"message": "OK"
		},
		{
			"service_id": "jftpl@0000",
			"node_id": "59aed4d0fe60",
			"state": "HEALTHY",
			"message": "OK"
		}
	]
}
UI: 200
```

## Задание 3

![Главный экран Artifactory](task03.webp)

## Задание 4

![Список репозиториев](task04.webp)

## Задание 5

```json
[ {
  "key" : "example-repo-local",
  "description" : "Example artifactory repository",
  "type" : "LOCAL",
  "url" : "http://localhost:8081/artifactory/example-repo-local",
  "packageType" : "Generic"
}, {
  "key" : "myapp-local",
  "description" : "",
  "type" : "LOCAL",
  "url" : "http://localhost:8081/artifactory/myapp-local",
  "packageType" : "Generic"
} ]
```

## Задание 6

```text
./
./VERSION
./main.py
```

## Задание 7

```json
{
  "repo" : "myapp-local",
  "path" : "/myapp/1.0.0/myapp-1.0.0.tar.gz",
  "created" : "2026-12-19T09:37:07.556Z",
  "createdBy" : "admin",
  "downloadUri" : "http://localhost:8081/artifactory/myapp-local/myapp/1.0.0/myapp-1.0.0.tar.gz",
  "mimeType" : "application/x-gzip",
  "size" : "414",
  "checksums" : {
    "sha1" : "971965b6e56ff97e17cb08c0db733a220d6d6482",
    "md5" : "601050b177e503a500826207d301496c",
    "sha256" : "b6cfc922459ecb35ce2d21d77f4f73b386d71cbad5f18d57ebc422e0e15749a1"
  },
  "originalChecksums" : {
    "sha256" : "b6cfc922459ecb35ce2d21d77f4f73b386d71cbad5f18d57ebc422e0e15749a1"
  },
  "uri" : "http://localhost:8081/artifactory/myapp-local/myapp/1.0.0/myapp-1.0.0.tar.gz"
}
```

## Задание 8

![Контрольные суммы артефакта](task08.webp)

## Задание 9

```text
-rw-r--r--@ 1 ivantikholaz  staff  414 Dec 19 12:37 myapp-1.0.0.tar.gz
```

## Задание 10

```text
b6cfc922459ecb35ce2d21d77f4f73b386d71cbad5f18d57ebc422e0e15749a1  task09-download/myapp-1.0.0.tar.gz
    "sha256" : "b6cfc922459ecb35ce2d21d77f4f73b386d71cbad5f18d57ebc422e0e15749a1"
```

## Задание 11

![Дерево версий myapp](task11.webp)

## Задание 12

```json
{
  "repo" : "myapp-local",
  "path" : "/myapp/1.0.0/myapp-1.0.0.tar.gz",
  "created" : "2026-12-19T09:37:07.556Z",
  "createdBy" : "admin",
  "lastModified" : "2026-12-19T09:37:07.556Z",
  "modifiedBy" : "admin",
  "lastUpdated" : "2026-12-19T09:37:07.611Z",
  "downloadUri" : "http://localhost:8081/artifactory/myapp-local/myapp/1.0.0/myapp-1.0.0.tar.gz",
  "mimeType" : "application/x-gzip",
  "size" : "414",
  "checksums" : {
    "sha1" : "971965b6e56ff97e17cb08c0db733a220d6d6482",
    "md5" : "601050b177e503a500826207d301496c",
    "sha256" : "b6cfc922459ecb35ce2d21d77f4f73b386d71cbad5f18d57ebc422e0e15749a1"
  },
  "originalChecksums" : {
    "sha256" : "b6cfc922459ecb35ce2d21d77f4f73b386d71cbad5f18d57ebc422e0e15749a1"
  },
  "uri" : "http://localhost:8081/artifactory/api/storage/myapp-local/myapp/1.0.0/myapp-1.0.0.tar.gz"
}
```

## Задание 13

```bash
curl -s -u "admin:$PASSWORD" \
  http://localhost:8081/artifactory/api/storage/myapp-local/myapp/1.0.0/myapp-1.0.0.tar.gz \
  | grep "sha256" | cut -d'"' -f4 | sort -u
```

## Задание 14

```text
HTTP-код: 201
HTTP-код: 409
```

## Задание 15

```text
items.find({"repo": "myapp-local", "path": {"$match": "myapp/1.0.0*"}})
```
