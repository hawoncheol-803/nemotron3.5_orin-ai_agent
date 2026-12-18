# Jetson Orin Nano (8GB / 500GB SSD) 로컬 AI (Nemotron) 구축 및 Q&A 정리(제슨맘)
##  https://docs.robotis.com/docs/systems/omx/quick_start_guide/setup_software
## 1. 한글 입력기(`fcitx5`) 및 폰트 복구
- **질문:** 한글이 깨지고 입력기가 작동하지 않을 때 `fcitx5` 재설치 및 재부팅 방법
- **해결 명령어 (터미널 `Ctrl + Alt + T`에서 실행):**
```bash
sudo apt update && \
sudo apt install -y language-pack-ko fonts-noto-cjk && \
sudo locale-gen ko_KR.UTF-8 && \
sudo apt purge -y fcitx* ibus-hangul && \
sudo apt autoremove -y && \
sudo apt install -y fcitx5 fcitx5-hangul fcitx5-config-qt im-config && \
im-config -n fcitx5 && \
grep -q "GTK_IM_MODULE=fcitx" /etc/environment || echo -e "GTK_IM_MODULE=fcitx\nQT_IM_MODULE=fcitx\nXMODIFIERS=@im=fcitx" | sudo tee -a /etc/environment && \
sudo reboot
```
- **재부팅 후 설정:** `fcitx5-configtool` 실행 -> 오른쪽 목록에서 `Hangul`을 왼쪽(`Current Input Method`)으로 추가 -> `Ctrl + Space` 또는 `한/영` 키로 전환.

---

## 2. Jetson Orin Nano 사양 및 환경 확인
- **질문 1:** 오린 나노 메모리(RAM) 용량 및 SSD 용량 확인 명령어
  - 메모리 확인: `free -h` (`7.4Gi` 표시 -> **8GB 모델** 확인)
  - SSD 용량 확인: `df -h /`
  - JetPack 및 보드 모델명 확인: `cat /etc/nv_tegra_release && head -n 1 /proc/device-tree/model`
- **질문 2:** 터미널에 `(base) orin@localhost:~$`라고 뜨는데 가상 머신인가요?
  - **답변:** 실제(리얼) 젯슨 오린 나노 본체입니다. `(base)`는 파이썬 가상환경(Conda)이 활성화되어 있다는 표시일 뿐 기기 자체는 실제 하드웨어입니다.

---

## 3. 500GB SSD를 활용한 Swap 메모리 확장 (16GB)
- **질문:** 500GB SSD가 있는데도 Swap 설정을 해야 하나요?
  - **답변:** 네, 반드시 필요합니다. SSD(500GB)는 저장 창고이고 RAM(8GB)은 작업 책상입니다. 오린 나노는 CPU와 GPU가 8GB를 공유하므로, AI 모델 로딩 시 메모리 부족(OOM)으로 강제 종료되는 것을 막기 위해 SSD 일부를 비상용 보조 메모리(Swap)로 할당해야 합니다.
- **오류 해결 (`fallocate failed: Text file busy`):** 기존 2GB `/swapfile`을 끈 뒤 16GB로 재생성.
```bash
sudo swapoff /swapfile && sudo fallocate -l 16G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile && grep -q "^/swapfile " /etc/fstab || echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab && free -h
```

---

## 4. Nemotron 모델 선택 (3 vs 3.5)
- **질문:** Nemotron 3.5도 오린 나노 8GB에서 실행 가능한가요?
- **모델별 실행 가능 여부:**
  - **Nemotron 3 Nano 4B (Q4_K_M):** 실행 가능 (가장 안정적, 약 2.5~3GB 사용)
  - **Nemotron 3.5 Bolt E4B:** 실행 가능 (엣지 전용 소형 3.5 모델)
  - **Nemotron 3.5 Decision (8B):** 조건부 실행 가능 (에이전트 라우팅·판단 전용)
  - **Nemotron 3.5 Lightning (30B) / Super VL (120B):** 로컬 실행 불가 (메모리 초과, NVIDIA NIM 클라우드 API 연동 필요)

---

## 5. `llama.cpp`, 양자화, 빌드·컴파일 개념 정리
- **`llama.cpp`를 사용하는 이유:**
  - 거대 AI 모델을 오린 나노의 GPU(CUDA)에서 가볍고 빠르게 돌리기 위한 **전용 추론 엔진(실행기)**입니다.
- **양자화 (Quantization):**
  - AI 모델의 가중치 정밀도를 낮춰(예: 16비트 -> 4비트 `Q4_K_M`) 용량을 줄이고 속도를 높이는 압축 기술입니다.
  - `llama.cpp`는 원본 모델을 양자화(`GGUF` 변환)하는 도구이자, 이미 양자화된 `GGUF` 파일을 실행하는 엔진 역할을 합니다.
  - 사용자가 직접 허깅페이스(Hugging Face)에 업로드할 필요는 없으며, 이미 양자화되어 공개된 `GGUF` 모델을 명령어 한 줄로 자동 다운로드해 실행하면 됩니다.
- **빌드(Build) vs 설치(Install) vs 컴파일(Compile)의 차이:**
  - **컴파일(Compile):** 사람이 읽는 소스코드(C/C++/CUDA)를 젯슨의 ARM CPU 및 CUDA 8.7 GPU가 이해하는 기계어(0과 1)로 번역하는 과정입니다. (CUDA 커널 조립 구간인 30~60% 구간이 가장 오래 걸림)
  - **빌드(Build):** 컴파일을 포함해 소스코드 설계도로 내 기기에 최적화된 실행 파일(`llama-server`)을 직접 조립·제조하는 전체 과정입니다.
  - **설치(Install):** 이미 만들어진 완제품 프로그램을 복사해 바로 쓸 수 있게 배치하는 과정입니다.

---

## 6. `llama.cpp` GPU(CUDA) 빌드 및 Nemotron 실행 명령어
- **1단계: 빌드 도구 설치 및 CUDA 최적화 빌드 (최초 1회만 수행)**
```bash
sudo apt update && sudo apt install -y build-essential cmake git libcurl4-openssl-dev && \
pip install --break-system-packages -U huggingface-hub && \
PART1="https://github" && \
PART2=".com/ggml-org/llama.cpp" && \
git clone "PART1{PART2}" && \
cd llama.cpp && \
cmake -B build -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES="87" && \
cmake --build build --config Release -j\$(nproc)
```

- **2단계: Nemotron 3.5 모델 다운로드 및 첫 실행 (최초 1회만 수행)**
```bash
cd ~/llama.cpp && \
export PATH="HOME/.local/bin:PATH" && \
hf download nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB --include "*Q4_K_M.gguf" --local-dir models && \
./build/bin/llama-server -m models/Nemotron-3.5-Bolt-E4B-Q4_K_M.gguf -ngl 24 -c 2048 --port 5000 --host 0.0.0.0
```

- **3단계: 재부팅 후 다시 켤 때 (인터넷 없이 5초 만에 실행)**
```bash
cd ~/llama.cpp && \
./build/bin/llama-server -m models/Nemotron-3.5-Bolt-E4B-Q4_K_M.gguf -ngl 24 -c 2048 --port 5000 --host 0.0.0.0
```

- **접속 방법:** 터미널에 `server is listening` 메시지가 뜨면 웹 브라우저 주소창에 `http://localhost:5000` 입력.

- **3단계: 재부팅 후 다시 켤 때 (인터넷 없이 5초 만에 실행)**
```bash
cd ~/llama.cpp && \
./build/bin/llama-server -m models/*Q4_K_M.gguf -ngl 999 -c 4096 --port 5000 --host 0.0.0.0
```

- **접속 방법:** 터미널에 `server is listening` 메시지가 뜨면 웹 브라우저 주소창에 `http://localhost:5000` 입력.

## 7. 로컬 AI(On-Device AI)와 OMX-AI 활용
- **로컬(Local) 실행이란?:** 외부 클라우드 서버가 아니라 내 책상 위 젯슨 오린 나노의 GPU와 SSD만으로 AI를 직접 구동하는 방식입니다.
- **인터넷 연결 여부:** 맨 처음 모델 파일을 다운로드할 때만 인터넷이 필요하며, 다운로드 완료 후에는 **와이파이나 랜선이 완전히 끊긴 오프라인 상태에서도 정상 작동**합니다.
- **ROBOTIS OMX-AI 작업 활용:** 인터넷 없는 연구실이나 현장에서도 터미널 오류 해석, ROS 2/파이썬 제어 스크립트 작성, 매뉴얼 텍스트 첨부 질의응답용으로 활용할 수 있습니다.


드디어 성공입니다! 진짜 NVIDIA 네모트론 3.5 모델이 젯슨 오린 나노에서 정상적으로 로딩되어 가동되었습니다!
로그 맨 아래 두 줄을 보시면 완벽하게 켜진 것을 알 수 있습니다.
• server_run_i: model loaded (모델 메모리 탑재 완료)
• server_on_li: listening on http://0.0.0.0:5000 (채팅 서버 대기 중)
(중간에 보이는 NvMapMemAllocInternalTagged failed: error 12 메시지는 일부 레이어를 GPU에 올리려다 여유 공간만큼만 GPU에 자동 배분하고 나머지를 스왑/CPU 메모리로 넘기면서 뜨는 단순 안내 로그이므로, 아래에 model loaded가 떴다면 전혀 걱정하지 않으셔도 됩니다.)

결과
0.14.551.680 W resolve_fused_ops: Flash Attention not supported, set to disabled
0.14.710.295 I cmn          init: llama threadpool init, n_threads = 6
0.16.274.023 I srv    load_model: initializing, n_slots = 4, n_ctx_slot = 2048, kv_unified = 'true'
0.16.337.450 I srv  server_run_i: model loaded
0.16.339.167 I srv  server_on_li: listening on http://0.0.0.0:5000

지금 바로 한국어로 대화해 보세요!

1. 브라우저 창으로 이동: 아까 열어두신 채팅 화면 탭으로 이동합니다. (창이 닫혔다면 크롬/파이어폭스 주소창에 http://localhost:5000 입력)
2. 새로고침(F5): 화면을 한 번 새로고침해서 방금 켠 네모트론 3.5와 새로 연결합니다.
3. 한국어로 인사 건네기: 채팅창에 **"안녕 오린! 너는 누구니? 한국어 할 수 있어?"**라고 입력해 보세요!

💡 다음번에 다시 켤 때 쓸 최종 명령어 (기억해 두세요)

방금 실제로 실행에 성공한 정확한 파일명으로 재실행 명령어를 쓰시면 됩니다.
(만약 다음에 켤 때 GPU 메모리 경고 로그조차 없이 더 매끄럽게 켜고 싶다면 -ngl 24 대신 -ngl 18로 숫자만 살짝 낮춰서 실행하시면 됩니다.)
bash
cd ~/llama.cpp && ./build/bin/llama-server -m models/Nemotron-3.5-Bolt-E4B-Q4_K_M.gguf -ngl 18 -c 2048 --port 5000 --host 0.0.0.0
Use code with caution.
브라우저(http://localhost:5000)에서 새로고침 후 네모트론 3.5에게 한국어로 첫 질문을 해보셨나요? 한국어 대답이 잘 나오는지 결과를 알려주세요!


용량이 다 차서 실행이 안되서 용량을 늘임
cd ~/llama.cpp && ./build/bin/llama-server -m models/Nemotron-3.5-Bolt-E4B-Q4_K_M.gguf -ngl 18 -c 4096 -np 1 --port 5000 --host 0.0.0.0
