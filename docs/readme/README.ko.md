[English](../../README.md) | [한국어](README.ko.md)

<div align="center">
  <img src="../../src/LiveDialogueTranslator.App/Assets/IconSizes/LiveDialogueTranslator-256.png" width="88" alt="LiveDialogue Translator" />
  <h1>LiveDialogue Translator</h1>
  <p>마이크와 PC 소리를 화자별로 구분하고 번역 자막으로 표시합니다.</p>
  <p>지원 환경 | Windows x64 | C# / WPF | .NET 8</p>
  <p><a href="https://github.com/Me-in-U/LiveDialogue-Translator/releases/latest/download/LiveDialogueTranslatorSetup-x64.exe"><strong>Windows용 다운로드</strong></a> | <a href="https://github.com/Me-in-U/LiveDialogue-Translator/releases">릴리스 기록</a></p>
</div>

![실시간 자막 화면](../assets/screenshots/main-captions.png)

## 시작하기

1. 위 설치 파일을 실행하고 LiveDialogue Translator를 엽니다.
2. 입력 소스에서 시스템 소리나 마이크를 선택합니다. 회의에서 상대방과 내 목소리를 함께 받으려면 두 입력을 모두 켭니다.
3. 음성 인식 모델과 화자 구분 방식을 선택합니다. 번역이 필요하면 대상 언어를 지정합니다.
4. 모델 접근 권한을 요청하면 Model Manager에서 Hugging Face 설정을 확인합니다.
5. **Start capture**를 누릅니다. 기본 창에서 자막을 확인하거나 투명 오버레이를 켜 다른 창 위에 표시할 수 있습니다.

## 실행 환경

Windows 실시간 캡션을 켤 필요가 없습니다. 앱이 직접 소리를 받아 로컬에서 음성을 인식하고 화자를 구분합니다. Windows 표시 언어에 따라 한국어나 영어로 시작합니다.

처음 준비하거나 캡처를 시작할 때 Python 실행 환경과 모델 파일을 내려받아 몇 분이 걸릴 수 있습니다. Python은 별도로 설치할 필요가 없습니다. 다음 실행부터는 저장된 파일을 재사용합니다.

NVIDIA CUDA는 선택 사항입니다. 메모리가 부족하면 작은 음성 인식 모델로 시작하고 화자 구분은 나중에 켜세요.

[모델별 하드웨어 요구 사항](../../README.md#model-combination-hardware-guide) | [화면 안내](../screenshots.md) | [소스 빌드](../../README.md#build-and-package)
