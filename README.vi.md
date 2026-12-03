> **Bản cộng đồng tiếng Việt do Xone bảo trì, fork từ [pierrecinema/ai-music-studio](https://github.com/pierrecinema/ai-music-studio) (GPL-3.0). Không phải sản phẩm thương mại của Xone; mọi công lao phần lõi thuộc tác giả gốc.**

[English](README.md) · **Tiếng Việt**

# AI Music Studio (bản tiếng Việt)

**Studio âm nhạc AI miễn phí, mã nguồn mở cho Windows:** tạo bài hát, loop liền mạch và stem bằng AI ngay trên máy của bạn; tách bài hát thành stem, chuyển âm thanh thành MIDI, cho giọng hát AI hát giai điệu của bạn, chơi nhạc cụ AI, mix và mastering, rồi sắp xếp tất cả trong một studio (DAW) đầy đủ với piano roll, mixer, automation và plugin VST. Không cần tài khoản, không cần đăng ký gói. Trợ lý AI dùng được với Claude, ChatGPT, Gemini, Grok, hoặc hoàn toàn miễn phí và chạy cục bộ với Ollama.

Nhạc và lời của bạn luôn nằm trên máy tính của bạn.

## Chọn tiếng Việt

Mở **Cài đặt → Chung → Ngôn ngữ** và chọn **Tiếng Việt**. Toàn bộ giao diện (menu, Studio, mixer, mastering, công cụ AI, cài đặt) sẽ chuyển sang tiếng Việt. Các thuật ngữ quen dùng trong giới làm nhạc như track, clip, loop, stem, mixer, mastering, plugin, MIDI, BPM, LUFS, EQ, compressor, reverb, preset được giữ nguyên.

Trong trang **Tạo nhạc**, khi giao diện là tiếng Việt, ô chọn nhanh thể loại có thêm: V-Pop, Bolero, Vinahouse, Lo-fi Việt, Nhạc trẻ, Rap Việt, Dân ca. Bấm vào một thể loại sẽ thêm mô tả phong cách bằng tiếng Anh tương ứng vào ô prompt (các model nhạc hiểu thẻ tiếng Anh tốt nhất), ví dụ Bolero thêm `vietnamese bolero, slow rumba-bolero rhythm, nylon guitar, warm male vocal, nostalgic`.

## Cài đặt trên Windows

Không cần lập trình, không cần dòng lệnh: chỉ cần trình cài đặt. **Hiện chỉ có Windows 10/11 (64-bit).**

1. **Tải** `AIMusicStudio-Setup-<phiên bản>.exe` từ **[bản phát hành mới nhất](https://github.com/pierrecinema/ai-music-studio/releases/latest)** của dự án gốc.
2. **Chạy tệp đó.** Lần đầu, Windows có thể hiện cửa sổ màu xanh *"Windows protected your PC"* (Microsoft Defender SmartScreen). Lý do: trình cài đặt chưa được ký số (code signing) nên Windows chưa biết nhà phát hành. Đây **không phải cảnh báo virus**. Hãy bấm **More info** (Thông tin thêm), rồi bấm **Run anyway** (Vẫn chạy). Một số phần mềm diệt virus cũng có thể hỏi lại.
3. **Mở AI Music Studio.** Studio, piano roll, mixer và thư viện dùng được ngay.
4. **Cho các tính năng AI** (bài hát, loop, stem, mastering): ở lần khởi động đầu tiên, **trợ lý cài đặt** sẽ kiểm tra máy của bạn và cài gói phù hợp chỉ với một cú nhấp (*Khuyên dùng*, *Tất cả* hoặc *Chỉ Studio*). Các model được tải một lần (vài GB).

Ứng dụng tự kiểm tra và cập nhật bản mới (Cài đặt → Cập nhật). Cảnh báo SmartScreen chỉ xuất hiện với trình cài đặt tải bằng trình duyệt.

## Tính năng

| Mục | Bạn làm được gì |
|---|---|
| **Tạo nhạc** | Bài hát từ mô tả phong cách và lời (có giọng hát, không lời hoặc a cappella), loop liền mạch dài 1–16 ô nhịp bắt đầu đúng phách 1; chỉnh lời với nút chia phần, tự động chia cấu trúc và lời viết bằng AI; LoRA (nhập, tìm trên Hugging Face, tự huấn luyện); bài nguồn hoặc bài tham chiếu bằng kéo thả; nhiều bản thu với seed và hàng đợi. |
| **Thư viện** | Mọi bài hát, loop, stem và sample kèm tempo, thẻ và prompt; tìm theo tên, thẻ hoặc BPM; yêu thích; xuất WAV, AIFF, FLAC hoặc MP3. |
| **Studio** | DAW: track âm thanh và MIDI, kéo thả, vùng loop, marker, track tempo, lưới snap, công cụ kéo cắt, warp marker, automation, track return và send, nhóm track, hoàn tác / làm lại, lưu và mở dự án; thu âm với count-in, punch in/out; plugin VST3 / VST2, ASIO. |
| **Piano Roll** | Vẽ, chọn, di chuyển, quantize và xoá nốt; làn velocity; thu từ phím trên màn hình hoặc bàn phím MIDI; nhập và xuất tệp MIDI. |
| **Vocal Editor** | Giai điệu MIDI của bạn được hát với lời của bạn bằng các giọng tích hợp (Pop, Rock, Ballad, Soul, Rap) hoặc giọng DiffSinger. |
| **Nhạc cụ AI** | Ban nhạc ảo (tay trống, tay bass, tay guitar), dàn nhạc 13 nhạc cụ do AI chơi, nghệ sĩ solo AI, bộ tạo bài hát MIDI, bộ âm sắc nhạc cụ thật. |
| **Mixer** | Mỗi track một thẻ (mute, solo, fader, pan, send), đồng hồ độ lớn theo mục tiêu (streaming −14, podcast −16, to −9, phát sóng −23 LUFS) và trợ lý mix. |
| **Stem Splitter** | Tách bài hát thành giọng hát, trống, bass, piano, guitar và phần còn lại (Demucs); xuất remix (karaoke không giọng, bản không trống). |
| **Âm thanh → MIDI** | Cả bài hát, hoặc riêng giai điệu, bassline, trống, chuyển thành MIDI sửa được, kèm tempo, tông và hợp âm. |
| **Mastering** | Trợ lý mastering AI, EQ, EQ động, compressor, multiband, saturation / exciter, stereo, limiter true-peak theo mục tiêu LUFS, khớp tham chiếu, mastering cả album, xuất 8 định dạng. |
| **Chat AI** | Trợ lý âm nhạc cho hợp âm, lời và ý tưởng, có thể thao tác trong ứng dụng. Hỗ trợ Claude, ChatGPT, Gemini, Grok, Ollama hoặc máy chủ cục bộ. |

## Giấy phép của từng engine (đọc kỹ trước khi dùng nhạc thương mại)

Chính ứng dụng là phần mềm tự do theo **GPL-3.0**. Nhưng **mỗi model AI có giấy phép riêng**, và giấy phép của model quyết định bạn có được dùng nhạc tạo ra cho mục đích thương mại hay không (đăng kênh kiếm tiền, bán, dùng cho quảng cáo, nhạc nền cho cơ sở kinh doanh…). Bảng dưới đây lấy từ mã nguồn của dự án (`apps/server/services/music_engines.py` và phần ca sĩ); luôn kiểm tra lại model card gốc trước khi dùng thương mại.

| Engine | Giấy phép | Dùng thương mại? |
|---|---|---|
| ACE-Step v1 (3.5B) | Apache-2.0 | Được |
| DiffRhythm 1.2 | Apache-2.0 (mã và trọng số DiT) | Được |
| ACE-Step 1.5 (turbo, bản PyTorch) | Mã MIT; trọng số xem model card | Xem model card của trọng số |
| ACE-Step 1.5 XL / Turbo nhanh (acestep.cpp, GGUF) | Mã MIT (acestep.cpp); trọng số xem model card | Xem model card của trọng số |
| MusicGen small / medium / large | Trọng số CC-BY-NC 4.0 | **Không** — chỉ dùng phi thương mại |
| AudioLDM 2 (music) | CC-BY-NC 4.0 | **Không** — chỉ dùng phi thương mại |
| MusicLDM | Mô hình nghiên cứu, xem model card (nên coi là phi thương mại) | Không nên |
| Stable Audio Open (chưa tích hợp) | Stability AI Community License | Tuỳ điều kiện của giấy phép |
| Vocoder NSF-HiFiGAN (cho giọng DiffSinger, của OpenVPI) | CC BY-NC-SA 4.0 | **Không** — chỉ dùng phi thương mại |

Lưu ý thêm:

- Giọng DiffSinger (voicebank) do tác giả của từng giọng phát hành với điều khoản riêng: hãy đọc và chấp nhận điều khoản của giọng trước khi nhập.
- Nếu bạn làm nhạc để kinh doanh, hãy chọn engine có giấy phép cho phép thương mại (ví dụ ACE-Step v1 hoặc DiffRhythm) và tự kiểm tra lại điều khoản mới nhất của model.
- Tài liệu này chỉ mang tính thông tin, không phải tư vấn pháp lý.

## Báo lỗi, góp ý bản dịch

- Lỗi giao diện hoặc câu dịch chưa tự nhiên: mở issue trên kho `xonevn-ai/xone-ai-music-studio`.
- Lỗi phần lõi của ứng dụng: báo cho tác giả gốc tại [pierrecinema/ai-music-studio](https://github.com/pierrecinema/ai-music-studio/issues).
- Cách thêm hoặc sửa bản dịch: xem [docs/TRANSLATING.md](docs/TRANSLATING.md).

## Ghi công và giấy phép

AI Music Studio do **pierrecinema** (tác giả gốc) phát triển, theo giấy phép [GPL-3.0](LICENSE). Bản tiếng Việt chỉ bổ sung ngôn ngữ giao diện (`ui/vi.json`, `locales/vi.json`), các chip thể loại Việt Nam và tài liệu này. Mã nguồn bản fork được giữ công khai theo GPL-3.0.
