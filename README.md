<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&color=0:FFE0A3,100:F2994A&height=200&section=header&text=1e8%20Doggy&fontSize=58&fontColor=4A3428&fontAlignY=36&desc=%EC%84%9C%EC%9E%AC%EC%B2%A0%20%C2%B7%20Jaecheol%20Seo&descAlignY=58&descSize=20&animation=fadeIn" width="100%" alt="1e8 Doggy"></p>

<p align="center"><img src="https://readme-typing-svg.demolab.com?font=Noto+Sans+KR&weight=700&size=22&duration=2600&pause=900&color=E07A2E&center=true&vCenter=true&width=560&lines=Building%20physical%20%26%20edge%20AI;Go2%20%2B%20ROS%202%20%EC%9E%90%EC%9C%A8%EC%A3%BC%ED%96%89%20%EA%B0%9C%EB%B0%9C%20%EC%A4%91;Researching%20INT8%20quantization;Filee%20%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4%20Collaborator" alt="Building physical & edge AI"></p>

<p align="center">
  국립군산대학교 소프트웨어학과 3학년 · 피지컬 AI와 엣지 AI를 만들고 측정합니다<br>
  Software undergrad at Kunsan National University · building and measuring physical & edge AI
</p>

<p align="center"><img src="https://skillicons.dev/icons?i=python,cs,dotnet,ros,kotlin,java,linux,git&theme=light" alt="Python, C#, .NET, ROS, Kotlin, Java, Linux, Git"></p>

## 🦴 Publication
**※모든 연구는 교수님들의 자문을 받아 연구 설계, 실험, 분석 및 논문 작성 전반을 독립적으로 수행되었습니다.※**

🥉 **INT8 PTQ 객체 탐지에서 캘리브레이션 데이터의 객체 크기 분포에 따른 성능 영향 분석**<br>
*Performance Impact Analysis of Object Size Distribution in Calibration Data for INT8 PTQ Object Detection*<br>
**서재철**, 이석훈†, 정동원†, 정현준† · 한국정보기술학회 2026 하계종합학술대회 **동상** · [DBpia](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12901098)

> COCO 2017과 YOLO26으로 캘리브레이션 데이터의 객체 크기 분포(무작위·대형·소형·균형)를 바꿔 INT8 PTQ 성능을 비교했습니다. 치우친 분포는 특정 크기 객체의 성능을 선택적으로 떨어뜨렸고, 균형 분포는 기준선 근처에서 안정적이었습니다.<br>
> Skewed calibration sets selectively hurt specific object sizes under INT8 PTQ; a size-balanced set stays near baseline.

## 🐕 Research in progress

**[go2-local-navigation](https://github.com/SeoJCalive/go2-local-navigation)** · Unitree Go2 (MuJoCo) · ROS 2, SLAM Toolbox, AMCL, Nav2
- MuJoCo에서 가상 LiDAR로 SLAM 지도를 생성·저장하고, 저장 지도 위에서 AMCL과 Nav2(NavFn·DWB)로 방 사이를 주행하는 파이프라인 (별도 FIFO 브리지로 외부 RL 보행 정책 연동)
- 시뮬레이션 결과: SLAM 지도 저장(최대 위치 오차 0.08 m), 넓은 공간 5목표 **17/17**, 세 방 3목표 **16/16**(최소 여유 0.15 m), 지도에 없는 박스 우회 **20/20**, RViz 클릭 데모 **3/3**
- 데모 영상: [SLAM 지도 작성 (5×)](https://github.com/SeoJCalive/go2-local-navigation/releases/download/demo-videos/slam-mapping-5x.mp4) · [목표 3개 주행 (5×)](https://github.com/SeoJCalive/go2-local-navigation/releases/download/demo-videos/rviz-three-goals-5x.mp4) · *Simulation — LiDAR SLAM mapping & saved-map Nav2 navigation in MuJoCo*

## 🎾 Open source

**[Filee](https://github.com/KnifeLemon/Filee)** · Collaborator · [49 merged PRs](https://github.com/KnifeLemon/Filee/pulls?q=is%3Apr+author%3ASeoJCalive+is%3Amerged) (2 open)<br>
180+ 포맷을 오프라인에서 드래그로 변환하는 오픈소스 파일 변환기 (C# / .NET) · A drag-and-drop offline file converter
- 기능: 이미지 배경 제거, 원근 보정 크롭, `.fon` 비트맵 폰트 → TTF/OTF/WOFF, Garmin FIT · iCalendar · Apple Voice Memos 읽기, PDF 병합(원본별 북마크·용지 크기 통일), 설정 분야(Fields) 스위치·포맷 등급표, CLI `--json` 프리셋·엔진 힌트, 이미지 크기 범위(KB/MB), macOS 백그라운드 모드
- 품질: 언어 리소스 일괄 게시로 App 테스트 CI 약 10배 단축 및 커스텀 강조색 일괄 게시, PDF 병합·편집·PDF/A 변환 시 북마크·링크·폼 필드·페이지 라벨 보존, DDS 색상 채널 뒤바뀜 및 Markdown → PDF 중·일문 내 영문 폰트 수정, macOS DMG 레이아웃·빌드 의존성 고정

## 🏠 Projects

| Project | Stack | 설명 · Description |
|---|---|---|
| [network-systems-lab](https://github.com/SeoJCalive/network-systems-lab) | Python (stdlib) · TCP/JSON | 장애 시 ACK·재시도·우회 경로를 관찰하는 교육용 네트워크 시뮬레이터 · Failover routing simulator with web UI |
| [HANKAN](https://github.com/SeoJCalive/HANKAN) | C# · ASP.NET · SQLite | Windows 폴더를 웹 파일 공유 공간으로 만드는 서비스. AES-256-GCM 저장 암호화, DPAPI 키 보호, 공유 만료·변조 감지 · Self-hosted file sharing with encrypted storage |
| [lx-weekly-plan](https://github.com/SeoJCalive/lx-weekly-plan)<br>[lx.1e8doggy.com](https://lx.1e8doggy.com) | Bun · React 19 · TypeScript · SQLite | 🥈 **2026 미래내일 일경험 성과발표 우수상**<br>LX 주간업무 계획을 웹에서 실시간 미리보기와 함께 작성·단계별 결재(처→실→본부)·게시하고, 원본 한글 양식 그대로 hwpx로 출력하는 시스템 · Web-based weekly plan authoring, multi-stage approval, and hwpx export |

## 🐾 Activity

<p align="center"><img src="https://streak-stats.demolab.com?user=SeoJCalive&background=FFF8EE&border=F2C94C&ring=F2994A&fire=E07A2E&currStreakNum=4A3428&sideNums=4A3428&currStreakLabel=E07A2E&sideLabels=7A5A44&dates=9A7B66&stroke=F2C94C&date_format=Y.n.j" alt="GitHub streak"></p>

<p align="center"><img src="./profile-3d-contrib/profile-season-animate.svg" width="100%" alt="3D contribution graph"></p>

<p align="center"><img src="https://ghchart.rshah.org/E07A2E/SeoJCalive" width="100%" alt="SeoJCalive contribution graph"></p>

<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&color=0:F2994A,100:FFE0A3&height=110&section=footer" width="100%" alt=""></p>
