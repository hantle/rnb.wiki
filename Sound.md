

http://www.cocos2d-x.org/wiki/Audio

BGM 전체 템포를 바꾸거나 게임 중에 템포를 바꾸는 정도가 필요할 것으로 보임.

### BGM 전체 템포 바꾸기
BGM 플레이에서는 pitch를 변경하는 API는 제공하고 있지 않은 것으로 보임.

`CDLongAudioSource` 인스턴스를 얻으면 `AVAudioPlayer` 프로퍼티를 얻을 수 있고 여기서
pitch를 바꿀 수 있다고 하는데 확인이 필요 

- BGM을 background로 플레이하지 말고 `playEffect` 로 플레이하면 쉽게 pitch 변경가능함.
반복적인 비트인 경우 pitch 변경하고 반복되도록 하면 간단히 구현 될듯

- 위에서 BGM을 `playEffect`로 플레이 할 경우 `CDAudioSource`를 사용하는데(Long이 빠졌음.)
차이가 있는지 확인이 필요함

### 게임 중 템포 바꾸기
- BGM을 pause하고 위의 말한 방법대로 pitch 변경 후 다시 resume 하는 방법을 쓰면 될수도 있겠지만
수작업으로 변경되는 지점을 입력해야 할듯... 정확하지 않을 수도

- 반복되는 비트의 경우 `playEffect`로 변경 가능하나 BGM과 달리 효과음은
completion listener가 없어 언제 플레이가 끝났는지 알 수 있는 방법이 마땅찮음

[sound pitch pan gain?](http://stackoverflow.com/questions/4996103/sound-pitch-pan-gain)


***

### bpm
bpm 정보가 필요함.

특정 bpm의 곡을 구하든가 아님 툴을 이용해서 bmp을 구한 후 이 정보를 맵에 같이 넣어야 할듯
(정확도의 차이는 있는 것으로 보이나 툴은 많음.)

pan이 최대 2까지 조정되는 것으로 보이는데 두배까지 빨리 재생 가능 할듯...

aubio라는 라이브러리를 사용.
>./bpm/demo_bpm_extract.py 

실행하기 위해서는 아래 패키지를 설치해야 함.
> apt-get install python-aubio

### bpm to angle per second
1 beat에 180도 회전이 되어야 하므로 1 beat per seconde에 180을 곱해준다.

> aps = bpm / 60 * 180 = bpm * 3

