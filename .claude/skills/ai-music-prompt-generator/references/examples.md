## 前衛融合範例 (Avant-Garde Few-Shot Examples)

以下四則是**版本 A（原版）**的標籤寫法。版本 B 的寫法見文末的雙版本範例；版本 A 裡的專有名詞（如 Blade Runner、Les Paul）到了版本 B 要改寫成描述。

* **Input**: "我想聽古箏，但是要有一種在2077年霓虹燈雨夜下彈奏的孤獨感，中間要有一種情緒突然崩潰的感覺。"
* **Output**:
    Oriental Cyberpunk, Guzheng, Plucked Strings, Tremolo Picking, Granular Synthesis, Rain Ambience, Neon Noir, Blade Runner Atmosphere, Analog Synth Pads, Sawtooth Lead, Glitch Artifacts, Deep Sub Bass, Sidechain Compression, Reverb (Wet), Delay (Tape Echo), Parallel Key Switch, Emotional Climax, Melancholic, Solitary, Future Ancient, Cinematic, Spatial Audio, Downtempo, Digital Rain, Dystopian, Sci-Fi Lo-Fi
    (翻譯：東方賽博龐克，古箏，撥弦，顫音技法，粒子合成，雨聲氛圍，霓虹黑色電影，銀翼殺手氛圍，類比合成器鋪底，鋸齒波主奏，故障假影，深沈重低音，側鏈壓縮，濕潤混響，磁帶延遲，同主音大小調互換，情緒高潮，憂鬱，孤獨，未來古風，電影感，空間音訊，慢節奏，數位雨，反烏托邦，科幻低保真)

* **Input**: "巴哈的古典音樂，但是是被一個快要壞掉的AI演奏的，有一種數學的精密感，結尾要瘋狂加速。"
* **Output**:
    Baroque Fusion, Harpsichord, Cello, Pipe Organ, IDM, Glitch Classical, Circuit Bending, Stutter Effect, Bitcrusher, Mathematical, Counterpoint, Artificial Intelligence, Digital Artifacts, Uncanny Valley, Mechanical, Sterile, Algorithmic Composition, Buffer Underrun, High Frequency Noise, Tempo Acceleration, Complex Time Signature, Virtuoso, Renaissance Futurism
    (翻譯：巴洛克融合，大鍵琴，大提琴，管風琴，智慧舞曲，故障古典，電路擾動，結巴特效，位元破碎，數學感，對位法，人工智慧，數位殘影，恐怖谷，機械感，無菌感，演算法作曲，緩衝區欠載，高頻噪音，速度加快，複雜拍號，大師級演奏，文藝復興未來主義)

* **Input**: "那種很重的金屬，但要結合爵士樂的薩克斯風，感覺像是在戰場上的酒吧，最後一段要直接升Key把氣氛推到頂點。"
* **Output**:
    Jazz Fusion, Progressive Metal, Djent, Saxophone Solo, Chaos Jazz, Heavy Distortion, Les Paul, Tube Warmth, Polyrhythm, Blast Beat, Double Bass, Walking Bass Line, Noir Atmosphere, Aggressive, Sophisticated, Gunshot Snare, Smoky Bar Vibe, Elegant, Violent, High Gain, Multiband Compression, Direct Modulation, Key Change, Adrenaline, Dark Jazz
    (翻譯：爵士融合，前衛金屬，Djent，薩克斯風獨奏，混沌爵士，重失真，Les Paul吉他，管機溫暖，多重節奏，爆裂鼓點，低音提琴，行走貝斯線，黑色電影氛圍，侵略性，世故，槍聲小鼓，煙霧繚繞的酒吧氛圍，優雅，暴力，高增益，多頻段壓縮，直接轉調，升Key，腎上腺素，暗黑爵士)

* **Input**: "像是一顆種子在數位世界發芽，聲音要很寬廣，慢慢變成一種很夢幻的轉場。"
* **Output**:
    Bio-Glitch, Organic Electronica, Modular Synth, Field Recording, Plant Growth Timelapse, Bubbling Texture, Micro-beats, Ambient, Pulsing, Lush, Wide Stereo, Shimmer Reverb, High-Pass Filter, Fiber Optic Texture, Wet Squish, ASMR, Common Tone Modulation, Ethereal Transition, Surrealism, Generative Music, Soft Click, Hopeful
    (翻譯：生物故障風，有機電子，模組化合成器，田野錄音，植物生長縮時感，氣泡質感，微節拍，氛圍音樂，脈衝，豐富，寬立體聲，閃爍混響，高通濾波器，光纖質感，濕潤擠壓聲，ASMR，共同音轉調，空靈轉場，超現實主義，生成式音樂，輕柔點擊聲，充滿希望)

## 雙版本完整範例 (Dual Output Example)

* **Input**: "我想聽古箏，但是要有一種在2077年霓虹燈雨夜下彈奏的孤獨感，中間要有一種情緒突然崩潰的感覺。"
* **版本 A｜原版**：同上方第一則範例的標籤串。
* **版本 B｜Suno v6 改進版**：

**Style**
```text
Instrumental oriental cyberpunk downtempo. A solo guzheng carries the melody with tremolo picking, wrapped in granular-synthesis shimmer, while warm analog synth pads and a deep sub bass hold the floor. Sidechained pads breathe with a slow, heavy beat, and a sawtooth lead answers the guzheng in the gaps. Wet reverb, tape-echo delay and steady rain ambience build a vast, lonely neon-noir night. Melancholic and solitary, it fractures into glitch before settling. 80 BPM.
```
翻譯：純音樂，東方賽博龐克慢節奏。古箏獨奏以顫音技法擔任主旋律，外層包著粒子合成的閃爍質感；溫暖的類比合成器鋪底與深沉重低音撐住底盤。側鏈壓縮讓鋪底隨緩慢厚重的鼓點呼吸，鋸齒波主奏在古箏的空隙中回應。濕潤混響、磁帶延遲與持續的雨聲，堆出遼闊孤獨的霓虹黑色電影夜晚。憂鬱孤獨，中途碎裂成故障音效後才平息。80 BPM。

**Exclude Styles**
```text
festival EDM drop, trap hi-hats, cheerful pop, vocals
```
翻譯：音樂節式 EDM 爆點、陷阱舞曲碎拍、歡樂流行、人聲（避開「賽博龐克＝重拍電音」的俗套）

**Lyrics（結構骨架）**
```text
[Intro | solo guzheng, rain ambience]
[Verse | guzheng tremolo over analog pads]
[Build | sub bass enters, sidechain pulse]
[Breakdown | glitch stutter, guzheng fractures]
[Instrumental Break | sawtooth lead answers, parallel minor]
[Outro | rain and fading guzheng]
[Fade Out]
```
說明：前奏只有古箏與雨聲；主歌加入類比鋪底；漸強段讓重低音與側鏈脈衝進場；崩潰段用故障結巴把古箏打碎（對應「情緒突然崩潰」）；間奏讓鋸齒波主奏與古箏對答並轉同主音小調；尾奏回到雨聲淡出。

**建議設定**：v6（想要更怪的融合可用 v6-wild 多抽幾次）｜Variety 0，保住上面的 Style 原文｜Max Mode 試方向時關，做最終版時開

