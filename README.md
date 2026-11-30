<div align="center">

# Đào Tiến Khoa

**Data Science @ HCMUT · Year 2 · GPA 3.7/4.0 (first year)**

Machine Learning · Deep Learning · LLM · Quantitative Finance · Applied AI Systems

🏆 **1st Prize, VNG Track · 3rd Place Overall** — MLAI Hackathon 2026<br>
📄 **First author, ISAS 2026** — Top 5 Vietnamese teams · paper under IOP review<br>
🪐 **Galactic Problem Solver** — NASA Space Apps Challenge 2026

[About me](https://khoa-notebook.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ti%E1%BA%BFn-khoa-%C4%91%C3%A0o-61b887398/) · [Email](mailto:khoadao29082007@gmail.com)

</div>

## `> About me`

I'm a second-year Data Science student at Ho Chi Minh City University of Technology (HCMUT).
I work on machine learning, quantitative finance and AI systems. I enjoy taking a messy
real-world problem, building the data pipeline and model end to end, and checking every
result with careful evaluation.

Sinh viên năm 2 ngành Khoa học Dữ liệu, Trường Đại học Bách khoa TP.HCM. Mình làm về
machine learning, tài chính định lượng và hệ thống AI, từ xử lý dữ liệu đến mô hình và
sản phẩm hoàn chỉnh.

**Open to internships and research collaborations** in ML/DL, AI, data science and quantitative
finance. / Sẵn sàng cho các cơ hội thực tập và hợp tác nghiên cứu.

## `> Featured_projects/`

### 🏆 [NoSleepClub Support Desk](https://github.com/Tienkhoaa2908/NSC-helpdesk---MLAI-hackathon-2026) · MLAI Hackathon 2026

**1st Prize, VNG Track · 3rd Place Overall** across all three tracks, from nearly 200 teams at the start.

An AI-assisted IT help desk for VNG's *Escalation Referee* challenge. It reads a support
request in natural language, resolves routine cases, asks for missing information, and
escalates risky or authority-sensitive cases to a human reviewer. Each decision comes with
the reason behind it.

**My role:**
- Designed the **policy engine**: the LLM extracts structured facts, then versioned,
  deterministic rules classify each request as *Routine*, *Missing info*, *Beyond authority*
  or *Security risk*, with a rationale and the responsible team.
- Built the **support API**: input validation and redaction → Gemini extraction → policy
  evaluation → approved knowledge retrieval → preview and confirmation → case and audit
  storage in MongoDB.
- Built the **employee account lifecycle**: admin approval, bcrypt and AES-256-GCM,
  server-side sessions and audit logging.
- Built **request grouping** for shared FAQ topics and incidents, and contributed to the
  requester and admin UI/UX.

Mình thiết kế policy engine, xây API xử lý yêu cầu, luồng tài khoản nhân viên và tính năng
gom nhóm yêu cầu liên quan.

`TypeScript` · `Next.js` · `MongoDB` · `Gemini API` · `Vitest` · `Playwright`

[Live demo](https://nsclub-support-desk.vercel.app) · [Source & contributions](https://github.com/Tienkhoaa2908/NSC-helpdesk---MLAI-hackathon-2026#my-contributions) · [Official results](https://www.facebook.com/hutechuniversity/posts/pfbid02aDmtNL88SKFYwZUSW7gRMWut1BLRCKFEPxb2ZkhA3j2vRQx8P5epe2AaP63dhZ82l)

### 📄 [DLCS: BLE Indoor Location Prediction](https://github.com/Tienkhoaa2908/ISAS2026-DLCS) · ISAS 2026

**Top 5 among Vietnamese teams.** Paper accepted by the conference editors and now under
IOP review. **First author and team lead** (team SQ3K).

The system predicts which of 22 indoor locations a person is in from the Bluetooth Low
Energy signals of 25 beacons. A hierarchical Random Forest works on 10-second signal
fingerprints. A specialist model that reads 50 seconds of context proposes corrections for
rooms that are easy to confuse, and a directional gate decides whether each correction is
accepted.

**My role:** I led the team and was the main contributor to the paper. I built the **whole
algorithm and data pipeline**: reconstructing the fingerprint dataset (15,382 samples,
175 features), signal windowing and context features, the two-level Random Forest with
oversampling inside each fold, the long-context specialist and correction gate, temporal
smoothing, and session-grouped and leave-one-day-out evaluation. I also **presented the
paper** at the conference.

Mình dẫn dắt nhóm, là tác giả đóng góp nhiều nhất, xây dựng toàn bộ thuật toán, xử lý dữ
liệu và trực tiếp thuyết trình.

`Python` · `scikit-learn` · `imbalanced-learn` · `pandas` · `signal processing`

[Paper (PDF)](https://github.com/Tienkhoaa2908/ISAS2026-DLCS/blob/main/paper/ISAS2026_Paper139_Full_Paper.pdf) · [Method & results](https://github.com/Tienkhoaa2908/ISAS2026-DLCS#readme)

### 🪐 [Touch The Sky](https://github.com/Tienkhoaa2908/Touch-The-Sky---Nasa-space-apps-chanllenge-2026) · NASA Space Apps Challenge 2026 · team NoSleepClub

**Galactic Problem Solver** certificate, NASA Space Apps Challenge 2026.

A public web tool for the *Planet X and SPHEREx* challenge (rated Advanced). Users enter sky
coordinates, pull real infrared images from NASA's SPHEREx mission, and compare the same
region of sky at different times to spot moving or changing objects, alongside a learning
game for students.

**My role: backend for image comparison and time series.**
- **Archive search API:** queries the NASA/IPAC IRSA archive (SIA2) by coordinates, data
  release, detector, time window and wavelength, and returns clean, validated observation
  metadata with provenance.
- **Image-comparison API:** fetches FITS cutouts, reads each image's WCS/SIP coordinate
  solution and reprojects every frame onto one shared north-up grid, so images taken at
  different times line up pixel for pixel. It applies the same brightness scale and quality
  mask to every frame so differences can be compared fairly.
- **Time-series API:** loads a chronological set of observations in parallel and checks
  which frames are compatible (detector, mask policy, usable pixels, wavelength) before
  playing them as a sequence.
- **Reliability and security:** strict input validation, an allowlist of archive URLs,
  timeouts, a response cache and per-IP rate limiting with MongoDB, deployed as Python
  serverless functions on Vercel.

Mình phụ trách backend: tìm kiếm ảnh từ kho NASA/IRSA, căn chỉnh ảnh về cùng một lưới tọa độ
để so sánh hai thời điểm, và hệ thống hiển thị chuỗi ảnh theo thời gian.

`Python` · `Astropy` · `NumPy` · `FITS / WCS` · `REST API` · `Vercel Functions` · `MongoDB`

[Live app](https://touch-the-sky-nasa-space-apps-chanllenge-2026.vercel.app/?lang=en#night-sky) · [30-second pitch](https://github.com/dakiemdarktharr/nosleepclub_nasa_spherex/releases/download/pitch-v3/Touch-the-Sky-30s-v3.mp4) · [Certificate](https://github.com/Tienkhoaa2908/Touch-The-Sky---Nasa-space-apps-chanllenge-2026/blob/main/docs/assets/readme/space-apps-2026-certificate.pdf)

### 🧩 [NSC Multi-Harness · Kivuno](https://github.com/Tienkhoaa2908/NSC-Multi-Harness) · Team1 Vietnam UniHack 2026 · team NoSleepClub

A cross-platform desktop workspace where Codex, Claude and Antigravity work together on one
Git project. The team chats, plans tasks with dependencies, runs independent work in parallel
Git worktrees, and reviews every diff before it is merged. Plans are bought on Avalanche Fuji.

**My role:**
- **Blockchain payments on Avalanche:** wrote the Solidity contracts (`KivunoPlans`,
  `KivunoPlansSponsored`) and the whole checkout. Every account gets a browser-encrypted
  wallet, the buyer signs an EIP-3009 USDC authorization, a relayer pays gas, and the contract
  verifies the signature, blocks replays and records the plan and expiry on chain.
- **App update system:** in-app updates that verify size and SHA-256 before installing, with
  helpers for macOS and Linux and staged updates on Windows. Shipped cross-platform releases
  through CI with version-parity checks.
- **Claude integration:** connected Claude web, Desktop and Code to the workspace through
  OAuth and Kivuno's MCP server, with consent, per-project sharing and live connection status.
- Also routed slide work to background Codex harnesses and fixed Antigravity and Gemini sign-in.

Mình xây dựng toàn bộ hệ thống thanh toán blockchain trên Avalanche, hệ thống cập nhật ứng dụng
và phần tích hợp Claude vào không gian làm việc.

`TypeScript` · `Electron` · `React` · `Solidity` · `Avalanche` · `MCP` · `OAuth`

[Website & downloads](https://kivuno.vercel.app) · [Source & contributions](https://github.com/Tienkhoaa2908/NSC-Multi-Harness#my-contributions) · [Fuji contract](https://testnet.snowtrace.io/address/0xC3b323443C6964404880b04F949636f742671474)

### 📚 [eng-major](https://github.com/Tienkhoaa2908/eng-major) · solo project

A web app for learning technical English in AI, Data Science and Quantitative Finance by
reading real sources: paper abstracts, library documentation and financial reports. It has
60 lessons across 11 modules. Each lesson covers key terms, tap-to-translate reading,
IELTS-style questions that point to the evidence sentence, Vietnamese knowledge notes and
FSRS spaced repetition, plus five vocabulary games. Content is written ahead of time and
checked by an automated audit before every build, so the app runs as a fast static site
with no login.

Ứng dụng học tiếng Anh chuyên ngành AI, Data Science và Quant qua tài liệu thật. Mình tự
thiết kế và xây dựng toàn bộ.

`TypeScript` · `Next.js` · `FSRS` · `static site`

[Open app](https://eng-major.vercel.app) · [Curriculum](https://github.com/Tienkhoaa2908/eng-major/blob/main/docs/curriculum.md)

### 📈 [Vietnam Equity Quant Lab](https://github.com/Tienkhoaa2908/VietNam-equity-quant-lab) · solo project

A quantitative research system for Vietnamese equities. I built it end to end: daily data
collection for 121 HOSE stocks (2015–2026), a point-in-time stock universe, a trading
simulator that models Vietnam's market rules (lots of 100 shares, T+2 settlement, broker
fees and sell tax, slippage scenarios), walk-forward ML with purge and embargo, paper
trading, and a local dashboard connected to DNSE realtime data.

**My main strategy, C3,** picks a monthly Top-10 of liquid HOSE stocks above their 250-day
average. It ranks them on low volatility, 120-day relative strength and closeness to the
52-week high, with weights taken from each factor's past information coefficient.

**What the research found about the Vietnamese market** (2015–2026 historical backtests):
- **Simple factors beat ML.** C3 reached a rank IC of 0.057, compared with 0.036 for Ridge,
  0.027 for gradient boosting and 0.005 for logistic regression. None of 24 learned ranking
  models beat it.
- **HOSE rewards momentum, not pullbacks.** Waiting for an MA5/MA20 pullback before buying
  cut returns sharply. Buying at T+2 instead of the next open also lowered returns.
- **Market mechanics matter as much as the signal.** T+2 settlement without cash advance
  reduced CAGR by about 3.2–3.4 points. Liquidity sets a real capacity limit: a 1-billion-VND
  book is mostly tradable on VN100 (98–100% filled) but only about 59% on HNX.
- **Single-stock crashes are frequent and hard to predict.** In about 55% of months at least
  one Top-10 stock fell 10% or more, spread across 49 different symbols. Rank inside the
  Top-10 did not predict which stock would fail.
- **Many common ideas did not help.** Adapting factor weights to recent IC, macro data,
  inverse-volatility weighting and "don't add to losers" rules all failed to improve on C3.

Mình tự xây dựng toàn bộ hệ thống, từ thu thập dữ liệu, mô phỏng giao dịch theo luật thị
trường Việt Nam đến mô hình và dashboard. Nghiên cứu cho thấy trên HOSE, các yếu tố đơn giản
(biến động thấp, sức mạnh giá tương đối, gần đỉnh 52 tuần) hiệu quả hơn mô hình ML phức tạp.
Các yếu tố như thanh khoản, chu kỳ thanh toán T+2 và rủi ro sập giá từng mã ảnh hưởng lớn
đến kết quả.

`Python` · `scikit-learn` · `pandas` · `walk-forward ML` · `backtesting` · `DNSE API` · `CI`

## `> stack`

```text
ML / Data      Python · pandas · NumPy · scikit-learn · imbalanced-learn
Quant          backtesting · walk-forward validation · cross-sectional models
Backend / Web  TypeScript · Next.js · React · Electron · REST APIs · MongoDB · Vercel
Blockchain     Solidity · Avalanche · EIP-3009 · ethers
Science        Astropy · FITS / WCS
Engineering    CI · reproducible pipelines · Vitest · Playwright
```

## `> contact`

[LinkedIn](https://www.linkedin.com/in/ti%E1%BA%BFn-khoa-%C4%91%C3%A0o-61b887398/) · [khoadao29082007@gmail.com](mailto:khoadao29082007@gmail.com)
