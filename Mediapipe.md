# MediaPipe

## 개요

- 머신러닝 파이프 라인을 구축하기 위한 그래프 기반 프레임워크
- 크로스 플랫폼
- 오디오,비디오 스트림과 같은 데이터들이 그래프에 입력됨->object_localization 및 face landmark같은 정보 출력

## basic

아래는 Hand Detection의 그래프이다.

![image](uploads/cf283e99e7ab8bea9b8943dd222963bb/image.png)

 *  Packet
    - MediaPipe의 기본 데이터 흐름 단위
    - 타임스탬프와 공유 포인터를 포함
    - 복사가능, 사본에는 고유한 타임 스탬프 존재
 *  Graph
    - MediaPipe 처리시 패킷 흐름 경로
    - 임의의 입출력을 가지며, 분기를 갖거나 병합 가능
    - dataflow는 앞으로 흐르지만 뒤에서 loop 가능
 *  Nodes
    - 패킷을 생성하거나 소비, 그래프의 작업이 일어나는 곳
    - "Calculators" 라고도 함
 *  Steams
    - Packet Sequence를 전달하는 두 노드 사이의 연결
 *  Side Packets
    - 노드간의 사이드 패킷 연결은 단일패킷을 전달
 *  Packet Ports
    - 포트를 통해 전송 되는 패킷 유형
    - 출력 스트림 포트는 입력 포트 수에 관계없이 연결 가능

## [Calculators](./Calculators)

![image](uploads/10ae154bca9a6028b3620527a716f402/image.png)