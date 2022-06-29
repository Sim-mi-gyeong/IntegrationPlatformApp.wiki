Welcome to the IntegrationPlatformApp wiki!
### [각 파일 및 역할]

[network]

-  RetrofitClient.java : 서버 통신 설정 및 Connection/Read/Write 타임아웃 설정

-  RetrofitService.java : 서버 통신 메서드 정의

[data]

-  AudioData.java : Request Data 정의

-  VideoResponse.java : Response Data 정의

[ui]

-  WaveClass.java : 음성 녹음 및 Raw 파일 -> Wav 파일 변환

-  MainActivity.java : 버튼 클릭을 통한 챗봇 페이지 이동 페이지

-  MainActivity3.java : 채팅 화면 
    -  음성 녹음 및 wav 파일 변환
    -  서버 통신(Wav 파일 전송 -> MP4 파일 응답)
    -  챗봇 응답 영상 출력
