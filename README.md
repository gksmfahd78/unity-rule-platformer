# Unity to Unity · 움직임의 규칙을 정하는 플랫폼 게임

**2018 인디게임 위크엔드 · Unity 2018.2.12f1 · C#**

캐릭터가 절벽을 만나면 뛰어야 할까요, 돌아서야 할까요? 이 게임에서는 플레이어가 미리 정한 규칙이 답을 결정합니다. 캐릭터가 바닥에 처음 닿으면 오른쪽으로 걷기 시작하고, 이후에는 눈앞의 지형과 설정한 행동에 따라 움직입니다.

## 절벽을 만났을 때

1. [MoveAi.cs](Assets/Donghyun/Script/MoveAi.cs)에서 캐릭터의 오른쪽으로 레이캐스트를 쏩니다. 절벽 표시가 감지되면 그 표시 위치에서 아래쪽으로 한 번 더 쏴서 바닥이 있는지 확인합니다.
2. [AiEditor.cs](Assets/Junghee/Scripts/AiEditor.cs)의 `GetWhatToDo`가 조건과 거리에 맞는 행동을 고릅니다. 점프라면 힘을, 대시라면 지속 시간을 함께 넘깁니다.
3. 캐릭터는 선택된 행동을 실행합니다. 같은 장애물이 여러 프레임에 걸쳐 감지되더라도 이미 처리한 충돌체와 행동의 조합은 다시 실행하지 않습니다.

이 구조는 2020년 하이톤에서 만든 [Stork Delivery의 황새 이동 코드](https://github.com/gksmfahd78/stork-delivery/blob/master/Assets/Donghyun/Script/MoveAi.cs)에서도 볼 수 있습니다.

## 에디터에서 살펴보기

보관 중인 게임잼 프로젝트입니다. [기록된 에디터 버전](ProjectSettings/ProjectVersion.txt)에 맞춰 Unity Hub에서 프로젝트를 엽니다. [빌드 설정](ProjectSettings/EditorBuildSettings.asset)의 첫 장면은 [LoadingScene](Assets/Scenes/LoadingScene.unity)입니다. 규칙을 편집하는 화면은 [AiEditor](Assets/Scenes/AiEditor.unity)에서 볼 수 있습니다.

최신 Unity로 열 때는 복사본을 사용하세요. 당시 에디터와 함께 쓰던 플러그인은 별도 호환성 확인이 필요합니다.
