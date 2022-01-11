### **root 내용 가져오기**

- [https://zl3m4qq0l9.execute-api.ap-northeast-2.amazonaws.com/dev](https://zl3m4qq0l9.execute-api.ap-northeast-2.amazonaws.com/dev/)
- method: GET

사진첩의 root 경로에 있는 파일들과 디렉토리들을 불러옵니다.

응답의 예시는 아래와 같습니다.

```tsx
[
  {
        "id": "1",
        "name": "노란고양이",
        "type": "DIRECTORY",
        "filePath": null,
        "parent": null
    },
    {
        "id": "3",
        "name": "까만고양이",
        "type": "DIRECTORY",
        "filePath": null,
        "parent": null
    },
 .....
]
```

### **특정 디렉토리에 속하는 파일 / 디렉토리 불러오기**

- [https://zl3m4qq0l9.execute-api.ap-northeast-2.amazonaws.com/dev/](https://zl3m4qq0l9.execute-api.ap-northeast-2.amazonaws.com/dev/):nodeId
- method: GET

nodeId 하위에 있는 파일 / 디렉토리 목록을 불러옵니다.

응답의 예시는 아래와 같습니다.

```tsx
*// https://zl3m4qq0l9.execute-api.ap-northeast-2.amazonaws.com/dev/1 호출 시*[
    {
        "id": "5",
        "name": "2021/04",
        "type": "DIRECTORY",
        "filePath": null,
        "parent": {
            "id": "1"
        }
    },
    {
        "id": "19",
        "name": "물 마시는 사진",
        "type": "FILE",
        "filePath": "/images/a2i.jpg",
        "parent": {
            "id": "1"
        }
    }
]
```

두 API에서 사용하는 데이터의 형태는 모두 아래의 형태를 띕니다.

```tsx
{
  "id":       string *// 문자열로 된 Node의 고유값입니다.*"name":     string *// 디렉토리 혹은 파일의 이름입니다. 화면에 표시할 때 사용합니다.*"type":     string *// 파일인지 디렉토리인지 여부입니다. 파일인 경우 FILE, 디렉토리인 경우 DIRECTORY 입니다.*"filePath": string *// 파일인 경우에 존재하는 값입니다. 해당 파일 이미지를 불러오기 위한 경로가 들어있습니다.*"parent":   object | null {
    "id": string *// 해당 Node가 어디에 속하는지 나타내는 값입니다. parent가 null이면 root에 존재하는 파일 / 디렉토리입니다.*}
}
```

### **이미지 불러오기**

- Node의 filePath 값을 아래의 값과 조합하여, 이미지를 불러올 수 있는 주소를 만들 수 있습니다.
- filePath 맨 앞에 /가 포함될 수도 있으므로, 아래의 값과 잘 조합하여 이미지를 불러오도록 합니다.

```tsx
https:*//fe-dev-matching-2021-03-serverlessdeploymentbuck-t3kpj3way537.s3.ap-northeast-2.amazonaws.com/pu*
```