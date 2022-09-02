## ⚡️ STEP 3 트러블 슈팅 

### 1. 원하는 JSON 정보만 매핑하기

```swift
{
  "coord": {
    "lon": -122.08,
    "lat": 37.39
  },
  "weather": [
    {
      "id": 800,
      "main": "Clear",
      "description": "clear sky",
      "icon": "01d"
    }
  ],
  "base": "stations",
  "main": {
    "temp": 282.55,
    "feels_like": 281.86,
    "temp_min": 280.37,
    "temp_max": 284.26,
    "pressure": 1023,
    "humidity": 100
  },
	...
}
```
<br>

서버에서 받아 온 날씨 정보 중에서 `"weather"` 부분만 필요하기 때문에 해당 부분만 가져오도록 서버에 요청하고자 했는데 찾을 수 없었습니다. 

JSON 데이터를 매핑하는 모델은 받아오는 모든 정보를 담고 있어야 한다고 잘못 이해하고 있었던 것으로 JSON 데이터에 구조만 맞춰주고 필요한 정보만 모델이 가지고 있도록 했습니다.
<br>

```swift
struct WeatherInfo: Decodable {
    let main: String
    let icon: String
}

struct Weather: Decodable {
    let weather: [WeatherInfo]
}
```

<br>


### 2. 위치에 따른 날씨 정보 받아오기
`CLLocationManager`를 사용하여 현재 위치의 위도, 경도를 얻어 서버에 해당 위치의 날씨 정보를 받아오도록 했습니다. 
<br>

```swift
locationManager.delegate = self
locationManager.desiredAccuracy = kCLLocationAccuracyBest
locationManager.startUpdatingLocation()
        
guard let coordinate = locationManager.location?.coordinate else { return }
fetchWeather(coordinate: coordinate)
```
<br>

**시뮬레이터로 위치 정보 확인하기**

해당 코드만 적으면 위도, 경도를 얻어올 수 있지 않을까 했는데 계속 위치를 찾지 못하는 에러가 발생했습니다. 시뮬레이터에 있는 기본 지도 앱을 실행했을 때도 위치를 받아오지 못하는 것을 보고 시뮬레이터 문제라고 생각했습니다. 알고보니 위치를 가져온다는 의미 자체가 GPS 정보를 통해 가져오는 것인데 시뮬레이터에는 위치를 특정할 수 없어서 발생했던 문제였습니다 😅
<br>

![](https://i.imgur.com/ZzZe2fU.png)
<br>

시뮬레이터 설정에서 `Custom Locatoin`으로 직접 위도, 경도를 설정해주어 확인할 수 있었습니다!
<br>

**위치 권한 요청 시점**
위치 정보를 받아오기 위해서는 권한 요청이 필요한데 일기장을 생성할 때 권한 요청을 하면 날씨 이미지가 뜨지 않는 문제가 있었습니다. 요청을 허락받는 동안 이미지를 받아오기 때문이었습니다.

권한을 요청하는 시점을 일기장 생성할 때가 아닌 앱을 실행했을 때 바로 요청하도록 해서 일기장 생성 시에는 바로 날씨 이미지를 받아올 수 있도록 했습니다. 앱을 실행하자 마자 권한을 요청하는 것이 사용자에게 먼저 확인 받는 의미도 있고 다른 일반 앱들도 그러한 것 같아 시점을 변경했습니다.

<br><br>

### 3. CoreData에 이미지 저장하기
저장할 때 받아온 날씨 이미지를 다시 띄우기 위해서는 이미지를 CoreData에 저장해야 했습니다.
Entity의 Attribute 타입에 `UIImage`가 없어 CoreData에는 이미지를 저장할 수 없는건지 고민했습니다.

찾아보니 `Binary Data`라는 데이터 타입이 있어 우선 이미지를 `Data` 형식으로 저장한 후 이미지를 사용할 때 `UIImage(data:)`를 통해 `UIImage`로 변환한 후 사용했습니다.

<br><br>