# PicoLHSync — consolidated status, qualification and execution policy

## Актуальный статус — 2026-12-30

**Последующее обновление (2026-12-30):** физический шлем успешно загружен на Pico OS 5.13.7 b9665 с восстановленным Magisk 30.7 и root. LHSync v2.0.4 daemon запущен, прежние модули сохранены. SELinux Enforcing, пользовательский том доступен, 5/5 выборочных SHA-256 совпали. Владелец подтвердил калибровку и Face Tracking на 5.13.7 после рекалибровки и полного перезапуска PICO Connect. Автоматический старт калибровки остаётся известным ограничением; испытания ниже относятся к ранее квалифицированной 5.11.2. См. [актуальный план и фактические EDL/OTA результаты](Pico-Enhance-Virtual-Desktop-Integration-Plan.md).

**Решение:** использовать [LighthouseSync v2.0.4](https://github.com/ronaldburns/LighthouseSync/releases/tag/v2.0.4), commit `3a1273fbf6f98bfdf49af9b0edbb177da83daa02`, на собственном Pico 4 Pro. Реальный захват, первоначальная калибровка, работа нескольких устройств, Face Tracking (по подтверждению владельца) и автоматический bypass на Pimax Crystal проверены. Владелец сообщил о нормальной работе и хорошей воспринимаемой точности. **Практически пригодный кандидат, не полная метрологическая квалификация.** Не начинать заново портирование старого backend: внешний кандидат уже включает Frida/DMA reader Uboot, native Omni/Radtan и современный solver. Старый `feature/pico-support`, `e08e2c9d3386f8be49a68861620fa1ed98939ba8` (1.23), остаётся исследовательским baseline OBSERVE ONLY; его geometry/time flags не изменены. Исторические ограничения ниже относятся к старому коду, не к отдельно разрешённому испытанию внешнего релиза.

### Аудит и выбор кандидата

- LHSync 2.0.2 `f40bf4838c6683bb424f6a66e610add6332bf276`: 5/5 выбранных CTest PASS; старый Python discovery 294 теста: 1 CRLF failure, 2 setup errors, 1 skip, затем 15/15 затронутых тестов PASS в audit-copy. Не считать полным чистым suite. P3-H fresh replay 175/176 строк совпали (только wall time отличался), 21/21 conditioned fits, residual 0.36047°, lock held 21.25 s; физическая коррекция старого кода не доказана. Старые archives 66/66 SHA-256 matches.
- Поиск форков выявил integrated 2.0.4, SekiDesu01/LHSync-Pico4 pico-1 (`2cd7cc61dce68a0b71add568db3557ebf1528f2e`), legacy Uboot 1.28 и другие варианты. Seki и legacy Uboot не устанавливались; они fallback/reference. Ранние планы переноса и статус NOT RUN в утренних audit/recheck отчётах исторические, заменены результатом сегодняшнего запуска.

### Конфигурация и установка

- Pico 4 Pro A8110/PICOA8110, PUI 5.11.2 `smartcm.1725996131`, Magisk root uid=0, SELinux Permissive. Прошивку не меняли. История её первоначальной установки до октября не доказана.
- PICO Connect 10.6.6 PC/шлем, OpenHouse/Doorman, четыре Lighthouse 2.0 (channels 1/7/10/13). VRCFaceTracking 6.0.0 + Pico4SAFTExtTrackingModule 1.6.1.
- Windows root `C:\Dev\PicoLHSync-Release-Candidates`. Релиз ZIP шлема `ronaldburns-LighthouseSync-v2.0.4\LighthouseSync-pico-module-2.0.4.zip`, SHA-256 `f7d07ce8ad39fd5a280ce248501fd08a4d97efc48af911d9acd505f347af70dc`; ZIP ПК `LighthouseSync-steamvr-2.0.4.zip`, SHA-256 `d2607e220251323802f3d4e365945fd6f3567181928a6d72cc4f518f6309b812`. Сверены с digest релиза; первый также на Android. Исходники `source-v2.0.4` pinned на SHA релиза.
- Magisk module `lhsync` v2.0.4 активен, старый `questlhsync_pico` 1.23-pico-p1 сохранён с marker `disable`. Не удалять старый модуль. `lhsyncd` стартует при boot; Frida reader только при подключении PC. Лог шлема: `/dev/.lhsync/lhsyncd.log`.
- Driver `C:\Dev\PicoLHSync-Release-Candidates\installed-2.0.4\questlhsync` зарегистрирован `vrpathreg adddriver`; старый `C:\Dev\PicoLHSync\driver\questlhsync` не удалён, снят с регистрации. `activateMultipleDrivers=true` уже был. SpaceCalibrator external unregister оказался недостаточным: SteamVR повторно загрузил встроенную DLL. Через VRSettings задано `driver_01spacecalibrator.enable=false`, повторный restart подтвердил отсутствие DLL. Не удалять файлы и не включать два калибратора одновременно.
- Новый профиль `%LOCALAPPDATA%\LHSync`, старый `%LOCALAPPDATA%\QuestLHSync` сохранён. Manual host в новом settings.json `127.0.0.1:47280`, `adb forward tcp:47280 tcp:47280` доказал отдельный USB TCP test path. В реальной игре LHSync выбирал LAN через discovery, даже при PICO Connect USB. Владелец сообщил также работу PCVR по Wi-Fi. Не смешивать видео PCVR transport и camera TCP; ADB forward не обязателен для LAN игры.
- Сон: `stay_on_while_plugged_in=3`, `screen_off_timeout=-1`, `sleep_timeout=-1`, `mStayOn=true` и Awake после reboot. Настройки уже были, сегодня не менялись; не гарантируют бессрочный SLAM/камеры без USB и при снятом шлеме. В начале HMD connected, но OpenVR pose 0/20 valid; после надевания и движения 10/10 valid.

### Фактические результаты

| Испытание | Результат | Доказательство / ограничение |
|---|---|---|
| USB/ADB/Magisk install/reboot | PASS | PUI 5.11.2 и root сохранены; rollback готов |
| Реальный USB TCP, 12 s | PASS | 2306 F frames; cam0/1/2/3: 576/577/577/576, timestamp rates 50.00/50.02/50.02/49.95 Hz; 1956 B `pico/mav0`; последние drops 0 faults 0 |
| Initial physical live alignment | PASS | 09:19:04 host pose → 09:19:16 initial lock (~12 s); 793 sightings, median angular residual 0.2483°, 44/44 status samples locked за 12 s на месте |
| Multi-device | Owner functional PASS | 3 Vive Trackers + контроллер(ы), 405.8 s aligned/locked, 7181 sightings, median 0.310°, learned delay 44.88 ms. Независимый snapshot 2/3 tracker poses valid, 2/2 controller poses valid. Internal fit_report ~13–18 mm не независимая позиционная точность. |
| Face Tracking | Owner functional PASS | После конфигурации и полного reset streaming session; отдельные eye channels/OSC packets объективно не измерены |
| False lock after reconnect | FAIL → owner reports recovery | В пределах одного сеанса решения yaw -170°/87°/147°, `Locked` при неверном пространственном положении. Впоследствии владелец сообщил самостабилизацию. Дефект не считается исправленным. |
| Pimax Crystal auto-bypass | PASS | OpenVR REF-HMD Pimax, TrackingSystemName и ActualTrackingSystemName `lighthouse`, mode `lighthouse_hmd`, no link, no correction, no window. DLL загружена, CPU не измерен. |

### Эксплуатация, восстановление и evidence

**Pico:** запустить PICO Connect, подключиться к PC, включить SteamVR, станции и хотя бы один Lighthouse tracker/controller, надеть шлем. Медленно посмотреть на минимум 2, предпочтительно 3–4 станции, держать трекеры/контроллеры при себе. Проверить физическое соответствие координат, а не только `aligned/locked`. Если неверно: Overview → Recalibrate, проверить отсутствие SpaceCalibrator/SpaceSync, выключить яркие лампы/закрыть окно, в Developer pages → Cameras проверить ложные detections; оглядеть станции с устройствами рядом с телом. Reset room OpenHouse или границы Pico — только если есть подтверждение смены баз/границ, не по одному false lock. Если воспроизводится, Record session в Diagnostics и сохранить logs privately. При снятии шлема/выходе сегодня был transient no buffers/fault; длительный sleep/wake/reconnect не квалифицирован.

**Crystal:** достаточно закрыть SteamVR и PCVR-сессию Pico, подключить Pimax Crystal с Lighthouse Faceplate и заново запустить SteamVR. Сервис автоматически входит в native `lighthouse_hmd`, не открывает окно, не подключается к Pico и не применяет коррекцию. Не отключать глобально LighthouseSync и не добавлять custom launcher. Режим sticky на время процесса, поэтому при обратной смене также restart SteamVR. Последний переход Crystal→Pico ещё не проверен. Pico в LAN не должен влиять на этот режим по архитектуре; фактический Crystal PASS подтверждён, отдельный CPU benchmark и одновременная активная доступность Pico не тестировались.

#### Face Tracking: PICO Connect

Файл `%APPDATA%\PICO Connect\settings.json`, объект `lab`, изменить только два поля (до исправления 4/0):

```json
"faceTrackingMode": 1,
"faceTrackingTransferProtocol": 2
```

Документация: https://docs.vrcft.io/docs/hardware/vr/pico/pico4pe . На Pico включить Eye/Lip Tracking в LAB. Legacy Pico4SAFTExtTrackingModule 1.6.1 слушает UDP 29765; VRChat OSC UDP 9000, VRCFT local 127.0.0.1. Bound socket не доказывает реальную мимику. После изменения протокола полностью пересоздать PCVR и запускать VRCFT после соединения. На этом ПК прямой запуск VRCFaceTracking.exe из Downloads вызвал FileNotFoundException (не найден ModuleProcess); штатный запуск через Steam `steam://rungameid/3329480` или правильный working directory. Отдельный module process выдавал disposed UdpClient при shutdown/инициализации; не удалять SRanipal modules без установленной необходимости.

Если PICO Connect видит ПК, но кнопка Connect не реагирует: закрыть SteamVR, завершить PC PICO Connect (CloseMainWindow может свернуть его в tray), перезапустить **административным** PowerShell `Restart-Service -Name ps_service` (PICO Streaming Service). Обычный терминал получал access denied; с согласия владельца сделали через UAC; проверены смена PID 5664 → 38812, новый ps_server и Running. Запустить PICO Connect на ПК с working directory `C:\Program Files\PICO Connect`. На шлеме при необходимости сбросить только приложение:

```text
adb shell am force-stop com.picovr.picostreamassistant
adb shell am start -n com.picovr.picostreamassistant/.ui.MainActivity
```

Новый Connect, SteamVR, VRCFT. Владелец подтвердил восстановление Face Tracking. Не менять прошивку, границы или Steam Guard ради этого.

#### Rollback (только при необходимости)

- `C:\Dev\PicoLHSync-Release-Candidates\rollback-before-2.0.4` содержит `questlhsync_pico.tar`, `openvrpaths.vrpath`, `steamvr.vrsettings`, `old-driver`, `app-state` (старые headsets/stations). Tar SHA-256 `a75509116545ee9a3b3b107b314b230db33760aca3eff31dd2846f3054e60d37`, архив также на TrueNAS. Для отката закрыть SteamVR, восстановить требуемую регистрацию и settings с учётом новых драйверов, disable `lhsync`, снять disable marker у `questlhsync_pico`, reboot. Старый experimental backend не является принятым live correction release. Селективно удалить тестовый forward при необходимости `adb forward --remove tcp:47280`.
- `C:\Dev\PicoLHSync-Release-Candidates\rollback-before-face-fix\settings.original.json`, SHA-256 `bfe2a4577bce4619962850206d539cb39bf3ba3f16c2975c85a8e77dd47c7c8f`; новый файл в момент записи SHA-256 `ea1c7e283bc0a3171b775577d6436fe2df50076f317d1d28e67db5fad72d14c3`. Для отката закрыть PICO Connect, восстановить исходные два значения (4/0) или файл если других изменений не было; restart ps_service и PCVR. Прошивку не откатывать.

#### Evidence и дальнейший шаг

Canonical SMB `\\192.168.23.63\Torrents\Codex\PicoLHSync\Audit-20261230\` (Google Drive — downstream mirror). На момент закрытия записи **14/14 ранее опубликованных sidecar SHA-256** независимо проверены повторным чтением SMB. Индекс: audit/recheck/Uboot preflight; connected preflight; USB qualification; SteamVR diagnostic и tracker recheck; alignment PASS; multidevice/face diagnostic, face fix, session recovery; false-lock; Crystal autodisable PASS; old module TAR. Точные имена и хеши в `*.sha256` на SMB. Не публиковать private calibrations, serials и raw recordings в GitHub.

Приоритет: обычное использование 2.0.4, не возобновлять старый reverse engineering без воспроизводимого дефекта. При необходимости целевые проверки Crystal→Pico, холодный старт/reconnect/recenter и sleep/wake, количественная точность по физическим измерениям, несколько часов Wi-Fi, повторяемость false locks при освещении. Если воспроизводится — диагностическая запись и анализ минимального upstream fix. Без измерений не заявлять миллиметровую точность, устранение всех false locks или готовность собственного fork. Сегодня firmware, новый продуктовый репозиторий, upstream PR и release не менялись.

---

## Исторический статус 2026-10-20 — сохранён для собственного backend 1.23

**Branch:** `feature/pico-support`
**Baseline reviewed:** `6f43cf3a602c0ad8a62e314e784016d7b0cf8d31`
**Current decision:** the owner explicitly **removed the rootless-only requirement**. Root access is an allowed experimental tool on this owner-controlled Pico 4 Pro. Do not infer that an earlier rootless NO-GO is a project-wide NO-GO.

## 1. Active authorization and safety policy (supersedes older no-root recommendations)

- Root and `su -c` are permitted for necessary on-headset research, normal project camera reader execution, existing service/Binder access, inspection of libraries, logs, memory maps, and bounded diagnostics. No requirement to prove an equivalent unprivileged interface first. No per-command approval JSON or interactive yes cycle for ordinary authorized work.
- Keep operations proportionate, document commands and outputs, and prefer reversible experiments. Root itself is not an error or a blocker.
- Continue to protect the device from unintended firmware, SLAM, sensor configuration, factory-calibration, or tracking-service changes; back up and plan any necessary state-changing experiment before applying it. Root permission does not establish measurement correctness.
- Pico live lighthouse pose correction must remain disabled until independent geometry, timing, and safety validation. `OBSERVE ONLY`; `exact_time=false`, `mapping_verified=false`, `pose_verified=false`, `shared_buffer_identity_verified=false`, `frame_meta_bridge_verified=false`, `physical_event_verified=false`, `live_lighthouse_correction_allowed=false`.
- Historical `PROC_ACCESS_DENIED`, `METADATA_JOIN_INTERFACE_UNAVAILABLE`, and `NO-GO rootless` reports remain truthful for the original restricted procedures, **but no longer prohibit rooted follow-up**. Do not rewrite archival observations.
- Do not repeat identical captures or previously unproductive M2.8B/C/D probes without a new, decision-relevant question.

## 2. Working end-to-end subsystem (real hardware)

- Owner-controlled rooted **Pico 4 Pro**, Android 10 / Pico OS 5.11.2, fingerprint `Pico/Phoenix_ovs/PICOA8110:10/5.11.2/smartcm.1725996131:user/dev-keys`.
- Four active K0 cameras **C0/C3/C4/C5**, 640×480 RAW8 at approximately 25 Hz each, read from existing `pvr.ITrackingService` Binder transaction 19 into read-only SharedMemory. P1 reader / native QuestLHSync bright-spot detector / original `F` and `T` transport were tested over Pico Wi-Fi.
- PICO Connect headset identification in Windows OpenVR is validated; preliminary observing-only PC driver path and session recorder exist. No live lighthouse correction is enabled.
- Private manufacturer Omni/Radtan intrinsic/extrinsic assets were examined; optics adapter and draft camera order **C0→cam0, C3→cam1, C4→cam2, C5→cam3** exist but mapping / `HeadFromBody` are not independently accepted.
- Optical recordings demonstrate station-correlated spots. Controlled OFF/ON experiments identify stationary candidates associated with lighthouse channels **1, 7, 10, 13**. In a focused ~474s session there were **47,404 camera frames, 86,520 candidate blobs, 32,859 HMD pose records**, and 20 operator QPC markers. These spots are not guaranteed physical station emitter centers.

## 3. Major unresolved *practical* challenge — geometry and validation

- Existing station-center-constrained fits using three sessions (~969s total) gave a provisional camera PC-receive-to-pose shift of around **−94..−102 ms** (approximately −96 ms). This is an effective fitted alignment under uncertain source IDs, motion, timestamp, and clock drift — not exposure time.
- Q telemetry previously suggested roughly **3–5ms** median copy→PC-receive transport and **~25.8–27.7ppm** Pico↔PC rate drift on long recordings. These do not explain all of the −96ms offset alone.
- In a held-out 10-second-block split, joint fit with provisional −96ms achieved median reprojection **1.24px**, p90 **3.18px**; without the shift the cited baseline was median 2.05px, p90 6.99px. This is conditional on preliminary correspondences, not an unbiased real-world pose accuracy score.
- Crucial counterexample: leave-one-base-out medians were **9.27px (ch1), 44.67px (ch7), 8.07px (ch10), 36.0px (ch13)**. A separate station-center point-geometry check gave ~**0.19m 3D RMS** residual. This is the strongest reason to keep correction disabled. Reflections, wrong emitter-center assumption, association, body/head geometry, pose times, and rolling-shutter/exposure can confound one another.
- **P3-E update:** the original native solver accepted a fixed discrete candidate `HeadFromBody` rotation (`BodyToHead_-Y+X+Z`, diagnostic translation zero) on the 78 s selection recording, the 474 s focused recording, and the 418 s held-out recording. Identity control had no accepted alignment or lock; the candidate also retained accepted alignments for `all` and `upper` camera sets. This is repeatable offline geometry evidence, not a measured 6DoF transform: factory Body axes/translation, camera mapping, time model, and physical pose validity remain unverified. See [P3-E Geometry Bootstrap](P3-E-Geometry-Bootstrap.md).
- **Next required geometry experiment:** independently determine and validate the full 6DoF factory-Body-to-OpenVR-Head transform over varied poses with withheld validation. The zero-translation candidate cannot be installed as calibration. Use a vendor pose source only if its contract explicitly identifies factory `Body`; otherwise the frame tie requires a surveyed datum. No calibration or live change is authorized by the offline replay result.

## 4. Camera clock and metadata: what is proven, what is not

- Real 1204-row K0 timing capture: **301 observations per camera**; same grouping across four cameras, `seq` advances +2, `slot+114 == slot+122` throughout, `slot+122 − slot+130 = 225997ns` throughout, cadence ~40ms. Captured sequence has no drop in this window; this alone is not request namespace or optical-event proof.
- `slot+84` is **BOOTTIME at DataBuffer::lockForWrite**, not exposure. Normal reader intentionally chooses completed penultimate slot; same-frame lock→Java-copy observations median ~43.9ms, including roughly one 40ms frame period. Do not relabel this duration as sensor latency.
- Original installed `camx_core.so` acquired and SHA-pinned (`7502d93342e5efe4d96a53c08ca7dfc7778d0ca5c728a9a0905be2611c0f1a77`). Static CRM DQEVENT→CSLMessage field copies and callback dispatch identified. `quickcamera.core.so` registers callback and uses a request-indexed 38-slot timestamp ring. Its timeout fallback may use prior request's timestamp while current request ID stays in output.
- Original installed `libpvrtrackingbuffer.so` acquired and SHA-pinned (`ded0387ce77e4d358bc99c267f27ca49a0e40fc9651689d67a0cd56ba1386748`). `DataBuffer::unlockForWrite()` publishes **header ring index +0x0c** and does not overwrite **K0 slot+146** on traced successful path. Thus **`FrameMetaDate+8 → frame item+0x30 → slot+146 (`seq`)` is BINARY_STATIC_VERIFIED after publication**, not independently runtime-joined to callback logs.
- The publicly pinned ByteDance Phoenix online CSID path scales hardware QTIMER ticks as `ticks*10000/192` to nanoseconds; online/offline/BOOT_TS/frame-header alternatives exist. **EXACT_KERNEL_MAPPING_UNAVAILABLE**, so do not apply source-family clock semantics to running target blindly.
- Unknown: runtime selection of CRM event ID and timestamp producer, exact physical exposure event, fallback occurrence/source request ID, full cross-layer CRM frame-ID join, and a verified camera-clock↔SteamVR-pose-time transform. Root can be used to obtain useful new evidence, but no number of additional static source reports alone validates exposure or optics.

## 5. Host part

- `pico/tools/openvr_qpc_probe.py` already records Windows QPC bracketing around read-only `GetDeviceToAbsoluteTrackingPose(..., 0.0, ...)` queries. Synthetic tests pass. On 2026-10-20 the Python binding imported but SteamVR runtime was not running; real host baseline **HOST_RUNTIME_NOT_READY**, not failed software. Run during a regular VR session rather than creating more tooling.
- `prediction=0` does not provide physical sensor sampling time, and QPC brackets API call timing, not camera exposure time.

## 6. Near-term strategy / decision gate

**Recommended priority: deliver a useful observe-only, end-to-end geometry/timing validation on EXISTING data before more generic reverse engineering.**

1. Reproduce the best existing station-center solver and examine leave-one-station-out failure on private full captures with grouped, time-separated folds and station OFF negative controls; determine whether associations are real emitter centers or IR reflections.
2. Fit bounded relative pose time shift/drift jointly only as nuisance calibration parameters, compare against zero-shift and blinded held-out sessions. Do not hardcode −96ms or `slot+130` as a physical timestamp.
3. If existing data cannot discriminate reflected landmarks from station centers, design **one targeted** new rooted observation or optical setup that answers exactly that, not another generic K0 sweep.
4. During a natural SteamVR session, capture one existing host QPC baseline. Only after a validated offline model is available, consider controlled shadow replay then separately gated live correction.

**Go for further experiments:** a specific new observable or discriminating test is identified; bounded capture uses root as needed. **No-go for live correction:** bad held-out metric geometry/pose consistency or uncertain station association. Keep historical NO-GO decisions in their historical scope.

## Canonical reading order

- `pico/README.md` — P1 real capture, P2 geometry, PICO Connect sessions and timings.
- `pico/research/P3-A7-Frame-Metadata-Identity-and-Join.md` — library-acquisition and static K0 request sequence.
- `pico/research/P3-A6-M2.9-Exact-Kernel-Timestamp-Provenance.md` — source applicability limitations.
- `pico/research/P3-B-OpenVR-QPC-Host-Probe-20261017.md` — ready host-only read-only probe.
- `pico/research/P3-A4-Proof-Matrix.md`, `pico/research/P3-A6-Acceptance-Matrix.md` — claims, evidence and unchanged gates.

**Note:** This document changes *forward-looking permissions and prioritization*, not the truth of any historical read-only experiment or static proof.
