### 사용방법
1. 사진 태그에 onChange 이벤트 등록
```javascript
const handleFileUpload = async (e: React.FormEvent) => {
    e.preventDefault();
    const fileInput = e.target.files;
    const formData = new FormData();
    for (let i = 0; i < fileInput.length; i++) {
      formData.append('attach', fileInput[i]);
      const reader = new FileReader();
      reader.onload = (e) => {
        const dataUrl = e.target.result;
        filePreview.push(dataUrl);
        setFilePreview([...filePreview]);
      };
      reader.readAsDataURL(fileInput[i]);
    }
    try {
      const response = await api.uploadFile(formData);
      const fileArr = response.data.files;
      const filePath = [];
      for (let i = 0; i < fileArr.length; i++) {
        filePath.push(fileArr[i].path);
      }

      setProductData({
        ...productData,
        mainImages: filePath,
      });
    } catch (error) {
      console.log('사진첨부에러발생', error);
    }
  };
```
2. e.target.files 불러와서 response 지정하기<br>
우리의 api 문서에는 다중 파일 업로드 주소가 /files/이어서 클릭한 이벤트가 불러오는 곳이 
e.target.files입니다.<br>

3. formData 객체 생성하고 파일 추가하기 <br>
```javascript
const formData = new FormData();
```

우리들의 api도 config 부분에 content-Type을 지정합니다.
```typescript
uploadFile: (formData: any) =>
    axiosInstance.post('/files/', formData, {
      headers: {
        'Content-Type': 'multipart/form-data',
      },
    }),
```
인터페이스 formData는 키/값 세트를 구성하는 방법으로 제공하며, 이는 메소드를 사용하여 전송합니다. 인코딩 유형으로 설정된 경우 "multipart/form-data”을 사용합니다.

클라이언트가 서버에게 파일을 업로드할때 http 메시지가 content-type속성이 multipart/formData로 지정되며 정해진 형식에 따라 메시지를 인코딩하여 전송합니다. 

이를 처리하기 위한 서버는 multipart 메시지에 대해서 각 파트별로 분리해서 개별파일의 정보를 얻게 됩니다. 

이미지 파일도 문자로 이루어져 있기 때문에 이미지 파일을 스펙에 맞게 문자로 생성하여 http request body에 담아 서버로 전송하는 것입니다.
![image](https://github.com/PhoenixFE/orum-market-front/assets/121228672/4f679dbc-9884-420e-a4cf-53853a319a7e)

Message Body에 들어가는 데이터 타입을 HTTP Header에 명시해줍니다 → 명시해주는 필드가 바로 content-type입니다. 추가적으로 content-type 필드에 mime(multipurpost internet mail extensions ) 타입을 기술해줄 수 있는데 여러 타입 중 하나가 바로 multipart입니다.
```javascript
[FormData.append()]
```
객체 내부의 기존 키에 새 값을 추가하거나 `FormData`키가 아직 없는 경우 키를 추가합니다.

우리 api 문서에는 formData 키 값을 file로 지정하지 않고 attach로 지정합니다. 

여러개의 파일을 formData에 추가하려면 반복문을 활용하여 넣습니다.

```javascript
for (let i = 0; i < fileInput.length; i++) {
      formData.append('attach', fileInput[i]);

}
```

4. 상태값 업데이트
```typescript
const fileArr = response.data.files;
      const filePath = [];
      for (let i = 0; i < fileArr.length; i++) {
        filePath.push(fileArr[i].path);
      }

      setProductData({
        ...productData,
        mainImages: filePath,
      });
```
반복문을 활용해서 담은 files를 상태함수에 넣어서 값을 업데이트해줍니다.
<br>
5. 이미지 미리보기를 위한 상태값
```javascript
const [filePreview, setFilePreview] = useState([]);
```
<br>
6. FileReader
```typescript
for (let i = 0; i < fileInput.length; i++) {
      formData.append('attach', fileInput[i]);
      const reader = new FileReader();
      reader.onload = (e) => {
        const dataUrl = e.target.result;
        filePreview.push(dataUrl);
        setFilePreview([...filePreview]);
      };
      reader.readAsDataURL(fileInput[i]);
    }
```
fileReader 객체는 웹 애플리케이션이 비동기적으로 데이터를 읽기 위하여 파일의 내용을 읽고 사용자의 컴퓨터에 저장하는 것을 가능하게 해줍니다.
```javascript
FileReader.readyState
```
FileReader의 상태를 나타내는 숫자입니다. 
• EMPTY : 0 : 아직 데이터가 로드 되지 않았음.
• LOADING : 1 : 데이터가 로딩 중.
• DONE : 2 : 모든 읽기 요청이 완료됨.
<br>

```javascript
FileReader.result
```
파일의 컨텐츠입니다. 이 속성은 읽기 작업이 완료되고 읽기 작업의 초기화에 사용한 방식으로 결정된 데이터의 포맷이 정해진 후에 유효합니다.

```javascript
FileReader.onloaded
```
이벤트 핸들러입니다. 이 이벤트는 읽기 동작이 끝났을 때마다 발생합니다. 
(읽기의 성공이나 실패 여부는 상관없습니다.)
<br>
fileReader는 EventTarget으로부터 상속받았습니다. 언급된 모든 이벤트들은 addEventListener 메소드를 사용하여 listen하게 할 수 있습니다.
```javascript
FileReader.onload
```
load 이벤트의 핸들러입니다. 이 이벤트는 읽기 동작이 성공적으로 완료되었을 때마다 발생합니다. 
<br>
file 의 읽기 작업이 완료되고 result에 file의 컨텐츠를 빈 file 상태값에 넣습니다. 
```javascript
FileReader.readAsDataURL()
```
지정된 Blob의 내용을 읽기 시작하고 완료되면 결과 속성에 파일의 데이터를 나타내는 데이터 url이 포함됩니다.<br>
7. 미리보기
```javascript
{filePreview.map((filePreview, index) => (
            <img
              key={index}
              src={filePreview}
              alt={`File Preview ${index + 1}`}
              style={{ marginTop: '10px', maxWidth: '100%' }}
            />
          ))}
```
상태값을 map 함수를 이용해서 보여줍니다. 