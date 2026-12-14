<p><picture>
  <source media="(max-width: 640px)" srcset="assets/jaeuk-small.svg">
  <img src="assets/jaeuk.svg" width="100%" alt="이재욱 · Jaeuk Lee | 성균관대학교 | RTL 설계, 컴퓨터 구조, 아날로그 회로">
</picture></p>

**FPGA 가속기와 메모리 컨트롤러를 설계합니다.** 연산과 메모리 접근에 걸리는 사이클을 세어 병목을 찾습니다.

## 대표 프로젝트

<p><a href="https://github.com/skku970412/mnist-cnn-fpga"><img align="left" width="48" height="48" src="assets/fpga.svg" alt=""></a><strong><a href="https://github.com/skku970412/mnist-cnn-fpga">MNIST CNN 가속기</a></strong> &nbsp;<code>Verilog</code> &nbsp;<a href="https://github.com/skku970412/mnist-cnn-fpga/blob/main/results/mnist_board_accuracy_100_conv1k9_conv2out16_fc10_final.csv">보드&nbsp;기록</a><br>
100&nbsp;MHz에서 MAC 병렬화로 연산 시간을 <strong>8.938&nbsp;ms에서 0.675&nbsp;ms</strong>로 줄였습니다.</p>

<p><a href="https://github.com/skku970412/2025_W_URP_DDR2_bkctrl_sched"><img align="left" width="48" height="48" src="assets/memory.svg" alt=""></a><strong><a href="https://github.com/skku970412/2025_W_URP_DDR2_bkctrl_sched">DDR2 컨트롤러</a></strong> &nbsp;<code>SystemVerilog</code> &nbsp;<a href="https://github.com/skku970412/2025_W_URP_DDR2_bkctrl_sched/tree/main/script.zip/LOGS">실험&nbsp;로그</a><br>
행 충돌, 읽기·쓰기 혼합 등 <strong>7가지 시나리오</strong>에서 스케줄러별 읽기 지연과 공정성을 비교했습니다.</p>

<p><a href="https://github.com/skku970412/SAR-ADC"><img align="left" width="48" height="48" src="assets/adc.svg" alt=""></a><strong><a href="https://github.com/skku970412/SAR-ADC">8-bit SAR ADC</a></strong> &nbsp;<code>Spectre</code> &nbsp;<a href="https://github.com/skku970412/SAR-ADC/blob/main/SAR_ADC_01-16.pdf">설계&nbsp;보고서</a><br>
1&nbsp;MS/s로 시뮬레이션한 5개 공정 코너에서 <strong>ENOB&nbsp;7.90~7.92&nbsp;bit</strong>를 얻었습니다.</p>

<p><a href="https://github.com/skku970412/final_proj_EE_jolup"><img align="left" width="48" height="48" src="assets/charge.svg" alt=""></a><strong><a href="https://github.com/skku970412/final_proj_EE_jolup">YOLO-Charge</a></strong> &nbsp;<code>Arduino</code> &nbsp;<a href="https://github.com/skku970412/final_proj_EE_jolup/blob/main/assets/yolo-charge-poster.png">포스터</a><br>
모형 차량의 번호판 인증 후 무선 충전 코일을 <strong>±0.7&nbsp;cm 이내</strong>로 자동 정렬했습니다.</p>

## 오픈소스 기여

<p><img alt="Merged" src="assets/merged.svg" height="22" align="middle">&nbsp; <strong><a href="https://github.com/gem5/gem5/pull/3304">gem5 #3304</a></strong> &nbsp; RISC-V <code>mcycle</code>·<code>minstret</code> 쓰기 기능을 구현하고 회귀 테스트를 추가했습니다.</p>

<p><img alt="Merged" src="assets/merged.svg" height="22" align="middle">&nbsp; <strong><a href="https://github.com/verilator/verilator/pull/7890">Verilator #7890</a></strong> &nbsp;<code>$display</code>에 허용되지 않는 스트리밍 연결식을 넘기면 오류를 보고하도록 수정했습니다.</p>

<details>
<summary><strong>다른 프로젝트</strong></summary>

- [Transformer 추론 가속](https://github.com/skku970412/HW_SW_optimization) &nbsp; 사이클 모델을 이용한 처리량 예측과 설계 변수 탐색
- [4큐비트 양자 상태 복원](https://github.com/skku970412/quantum_msquddpm_lite) &nbsp; 잡음이 섞인 양자 상태에서 세 가지 복원 모델 비교
- [미소 객체 검출 데모](https://github.com/skku970412/smart_demo_bbox) &nbsp; 영상 위에 검출 결과를 표시하는 웹 인터페이스
- [스마트 약통](https://github.com/skku970412/-IoT-Project--Smart-smart-pill-bottle-Production-Project-with-arduino) &nbsp; 앱으로 설정한 복약 시간에 맞춰 열리는 아두이노 약통

</details>
