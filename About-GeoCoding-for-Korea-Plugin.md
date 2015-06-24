This QGIS Plugin is just for Korean, that can convert address in table to geometry, but can only Koran address. This plugin based on VWorld, Daum, Naver and Google GeoCoding API.

이 QGIS 용 플러그인은 테이블 내의 문자열로 된 주소를 지오메트리(geometry)로 변경해 줍니다. 또한 정제된 요청주소와 변환주소의 유사도를 계산하여 정확도를 평가하며, 이를 이용해 원 자료의 주소를 정재할 수도 있습니다.
![](https://lh5.googleusercontent.com/fNdV4Ty2DNxY2gglVaNxR-KaOnXWTyprcPQHkPwGSeLp50CIuiVpLazhOPAm8kifQehj7NW2Yqz9OwkPZfPIXNMnW8CCInNKebLEy20-dpKXttTPb4jXn3s3-cV6GhOS56rTtkw)

이 플러그인은 VWorld, 다음, 네이버, 구글의 지오코딩 API를 기반으로 동작합니다. 여러 지오코딩 서비스를 동시에 이용하기에 각각의 서비스를 이용하는 것보다 변환 성공률이 높습니다.
또한 정확한 검색이 되지 않은 경우에도 주소유사도와 거리편차를 이용해 변환된 위치의 정확도를 파악하고, 이 정보들을 바탕으로 원본 주소를 수정하여 정확한 위치를 찾을 수 있게 도와줍니다.