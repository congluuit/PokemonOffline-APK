# Danh sách lỗi, PokemonOffline_VI.apk (bản t55)

Cập nhật ngày 28/12/2026. Đã thử trên Redmi K80 (Android 16). Những phần chưa thử được trên máy thật nằm ở cuối file.

## Đã sửa trong bản này

1. **Máy chủ mở ra mạng Wi-Fi.** Nay chỉ nhận kết nối từ chính điện thoại đang chơi.
2. **Gói Khuyến mãi mua lại được nhiều lần.** Nay mua đúng số lần ghi trên nhãn.
3. **Bảng vật phẩm của máy chủ cũ hơn của game.** Đã thêm 606 món còn thiếu và tên, mô tả đi kèm.
4. **Lỗi trong log khi vào game** ở phần bạn bè, chat và đồng bộ khu vực. Máy chủ nay trả lời danh sách trống.
5. **Shop TM (loại 9) lẫn hàng và giá của shop thẻ tháng.** Lỗi này mới phát hiện, đã sửa.
6. **Cửa sổ hoạt động hằng ngày và Gói tháng** gặp lỗi NullReference khi thiếu dữ liệu.
7. **Yêu cầu thông báo và danh sách từ cấm** trước đây bị từ chối, nay có trả lời.
8. **Bỏ trống tên rồi bấm "Vào game"** nay có thông báo nhắc nhập tài khoản.
9. **Điểm Lễ hội** hiện 210, đúng mốc thưởng cao nhất, thay cho 99999999.
10. **Gói tháng còn chữ thử "Bắc Liêu Ninh"** nay ghi "Nhóm quà 1, 2, 3".
11. **Hình và chữ.** Biểu tượng ứng dụng, nhãn 16+, logo trong hộp thoát game và chữ Trung trên 16 ảnh nền giới thiệu đã thay hoặc làm mờ. Khoảng 250 ảnh chữ dịch sai đã vẽ lại, gồm toàn bộ huy hiệu hệ và 48 danh hiệu có khung mới.
12. **Chữ bị thu nhỏ.** Số chỗ ước tính dưới 60% giảm từ 200 còn 20.
13. **Tool GM.** Mọi món trong danh sách đều có hình và mô tả. 5 món game gốc không có hình (mã 20, 35, 52, 179 và 50342) dùng biểu tượng mới vẽ trong tool GM. Các món thuộc tính năng Khu nhà được ẩn vì tính năng này đóng ở bản offline và game không có hình cho chúng.
14. **Vùng hoang dã nơi nào cũng gặp cùng một Pokémon.** Nay mỗi khu có danh sách riêng theo bảng dữ liệu của game.
15. **Trận đấu dừng ngay khi hạ Pokémon đầu tiên của đối thủ.** Nay phải hạ hết cả đội, nên nhiều trận sẽ dài hơn trước.
16. **Danh sách tìm kiếm Pokémon luôn báo hết hạn.** Nay giữ đúng thời gian.
17. **Máy chủ tra bảng chậm.** Dựng đội hình một huấn luyện viên mất khoảng 60 ms mỗi lần. Đã thêm chỉ mục và bộ nhớ đệm.

### Tìm thấy khi thử trên Redmi K80 và đã sửa

18. **Cài đè bản mới nhưng game vẫn dùng chữ và giao diện cũ.** Game chỉ giải nén dữ liệu ở lần chạy đầu. Nay ứng dụng tự thay phần dữ liệu này khi gói dữ liệu đổi, tiến độ chơi giữ nguyên.
19. **Treo game khi ghép trận Giải vô địch thế giới.** Máy chủ gửi mã cấu hình ở chỗ cần số sao, nên màn hình ghép cặp cố vẽ hơn 1 triệu ngôi sao. Lỗi cùng loại ở Victory Road, đấu trường bang, thử thách và hội thi bắt bọ cũng đã sửa.
20. **Bục vinh danh và bảng xếp hạng thiếu nhân vật.** Nay hiện đủ người, trang phục và Pokémon.
21. **Đồng hồ trong game chạy theo giờ Trung Quốc.** Nay theo múi giờ của điện thoại.
22. **Đấu trường, bang hội, xếp hạng mở ngay từ cấp 1.** Nay mở đúng bước nhiệm vụ.
23. **Màn hình chính lỗi khi vào bằng nhân vật cấp cao.**
24. **Cửa và điểm bay trên bản đồ.** Đã sửa đường đi tới nhà thi đấu và chỗ đứng khi đến nơi.
25. **Công trình trong bang bị khóa sau khi vào bang.** Nay mở theo cấp bang.
26. **Bot mời Boss tấn công lặp lại nhiều lần.**
27. **Chữ quá nhỏ hoặc dính nhau** ở lời thoại NPC, hộp xác nhận, thông tin trận đấu và ghi chú nhà thi đấu.
28. **Huấn luyện viên trên đường mời đấu rồi không vào trận.** Bản gốc cũng bị. Nay 1.408 người đấu được, mỗi người một lần.
29. **Cửa sổ Nạp mở ra trống và không thoát được.** Nay hiện đủ các thẻ, bấm mua là nhận hàng ngay.
30. **Icon GM biến mất sau khi kéo sang chỗ khác.** Nay kéo tới đâu hiện tới đó. Khi icon nằm sát mép màn hình, thao tác vuốt quay lại của Android cũng không còn chen vào.
31. **Gặp Pokémon nhanh báo lỗi vì chỉ trả về 6 con.** Nay đủ 10 con như trên nút ghi.
32. **Nhiệm vụ Lễ hội không tính tiến độ.** Nay tính theo cấp, lực chiến và số loài đã bắt.
33. **Bảng Tứ thiên vương trống, điểm Đại sảnh danh vọng luôn bằng 0, điểm mùa giải hiện gấp đôi.**
34. **Phòng giao hữu thiếu đội hình và lực chiến của đối thủ.**
35. **Đối thủ máy lặp mãi một chiêu vô dụng.** Nay biết chọn chiêu, nên các trận khó hơn bản gốc.
36. **Danh sách sự kiện ngày lễ bị lặp, bot nói lại câu vừa nói trong kênh chat.**
37. **Đại sảnh Giải vô địch mở lần đầu rất chậm.** Dữ liệu nay được chuẩn bị sẵn sau khi vào game.
38. **Dải đội hình cập nhật trễ, nhãn nằm khuất dưới biểu tượng quả bóng, tên món quá nhỏ ở Shop đồ.**
39. **Vật nhặt trên đường không hoạt động.** Bản gốc trả lời sai mã vật phẩm nên game báo "Không tìm thấy NPC" liên tục khi đi đường. Nay 1.623 vật nhặt ở các khu đều nhặt được, quà lấy đúng theo dữ liệu game. Phần lớn chỉ nhặt được một lần, số còn lại tự hồi theo thời gian ghi trong dữ liệu, thường từ 1 đến 24 giờ.
40. **Đội hình của bot khác nhau giữa phòng chờ và bảng kết quả.** Nay bot giữ đội cho tới khi lực chiến thay đổi nhiều.
41. **Điều kiện tiến hóa, nút Đặt lại và nhãn Phẩm chất nhỏ tới mức không đọc được.**

### Sửa trong đợt cuối

42. **48 huấn luyện viên trên đường bị khóa ở cấp 999.** Danh sách trước ghi họ không có đội hình, điều đó sai. Dữ liệu vẫn đủ, nay họ mở từ đầu như những người khác.
43. **Nhân vật tự đi bị kẹt ở cổng Đường 2** sau trận với Sho-Tai.
44. **Nhãn dính hoặc cụt** như "X100Đổi", "Vàng3000". Khoảng 70 nhãn dài đã viết lại cho ngắn.
45. **Mô tả năm kỹ năng của Dấu vết nhà thi đấu** không khớp tác dụng. Đã viết lại theo đúng những gì kỹ năng làm.

46. **Vật phẩm dùng hết vẫn còn hiện trong túi với số lượng cũ.** Máy chủ không báo cho game xóa món đó. Lỗi này ảnh hưởng mọi vật phẩm, nay đã sửa.
47. **Hình nền và biểu tượng của một số sự kiện bị nhà phát hành xóa**, chỉ còn ô xám: Hội vườn xuân, pháo hoa, Công viên trí nhớ, album, Kho báu Meowth, Gacha vô hạn. Tôi ghép lại từ hình tương tự có trong game, chỗ nào không có thì vẽ mới.
48. **Công viên trí nhớ lật thẻ không ra hình** và thua sau 30 giây dù màn hình không có đồng hồ. Nay thẻ hiện đúng Pokémon và chỉ giới hạn theo số bước. Số bước còn lại trước đây bị trống, nay đã hiện. Tôi đặt 5 lượt chơi mỗi ngày.
49. **Pháo hoa trừ nhầm gói thẻ và chìa khóa Meowth.** Nay dùng đúng bốn loại pháo hoa.
50. **Cửa hàng Hội vườn xuân hiện giá 130 cho gói 30.**
51. **Bảng quà xếp hạng gắn huy hiệu hạng 3 cho hạng 4 đến 10.** Nay hạng 3 có mức quà riêng.
52. **Điểm danh ngày lễ bấm nhận không được quà.**
53. **Giới hạn vàng mỗi tuần của mùa giải hiện sai số.**
54. **Tab "Danh hiệu" ở cửa sổ nhân vật bị khung bên cạnh che.**
55. **Tool GM tìm không ra tên Pokémon khi gõ bằng bàn phím Telex**, vì "Char" bị đổi thành "Chả". Nay vẫn tìm được.
56. **Chữ quá nhỏ.** 52 nhãn hiện ra dưới khoảng 17 px trên màn hình cao 1080 px. Tôi nới khung hoặc rút gọn chữ, đo lại không còn nhãn nào dưới mức đó, trừ vài dòng vốn đã nhỏ trong bản gốc.
57. **Chữ dính vào nhau ở 60 chỗ**, ví dụ các thẻ bên trái của Trợ lý game. Bản gốc ép sát chữ cho tiếng Hán, nay đưa về bình thường.
58. **Tên Pokémon dài đè lên dải sao** ở thẻ Nâng sao, nay dải sao nằm dòng dưới.
59. **Nút và dải nền lệch mép khung** ở cửa sổ Pokémon: "Kích hoạt", "Tẩy luyện", "Nâng cấp", "EV", dải nền tên, số IV "Phòng thủ".
60. **Chữ trên nút chạm sát mép**, ví dụ "Tăng 1 cấp", "Nâng sao nhanh". Nay các nút thường đều chừa lề hai bên.
61. **Số PP của chiêu bị nút "Nâng cấp" che**, nay đã hiện.
62. **Thời gian còn lại của Trợ lý game quá nhỏ**, nay đọc được. Tiêu đề không còn đè lên quả bóng.
63. **Tiêu đề phòng giao hữu chồng nhau**, nay chia lại cột.

## Đã mở thêm cho bản offline

Máy chủ của nhà phát hành không có trong file APK, nên phần xử lý dưới đây do tôi viết mới dựa trên bảng dữ liệu của game. Luật chơi và phần thưởng lấy theo bảng có sẵn, chỗ nào thiếu thì tự đặt.

- **Hơn 40 sự kiện** chạy theo chu kỳ 28 ngày hoặc theo ngày, không hết hạn: điểm danh, nạp tích lũy, tiêu dùng, vòng quay, lật thẻ, bingo, ghép thẻ, tiệc lễ, vé thông hành, đua top.
- **Mã quà:** POKEMON, TANTHU, GACHA, OFFLINE. Mỗi mã dùng một lần.
- **Xã hội:** thư, bạn bè, trò chuyện, xem thông tin người chơi, xếp hạng.
- **Đấu:** đấu giao hữu, đấu trường, Giải vô địch thế giới, đấu trường bang 3 đấu 3.
- **Bang hội:** vào bang có sẵn hoặc tự lập bang, duyệt đơn, phong chức, quyên góp, cây ước nguyện, công nghệ, nhiệm vụ, boss bang, xếp hạng bang. Thành viên máy cũng tự góp công mỗi ngày.
- **Đĩa ước nguyện (616):** quay lên tối đa 6 tầng, dừng lại nhận quà hoặc quay tiếp. Bản gốc có đủ cửa sổ và bảng quà nhưng không có nút vào, nên tôi thêm nút. Cửa hàng đổi vé và các gói xu do tôi đặt, gồm 12 xu miễn phí mỗi ngày.
- **Dấu vết nhà thi đấu (181):** bản đồ chung với bot theo chu kỳ 28 ngày, có ô khám phá, thủ lĩnh, phái cử, càn quét, kỹ năng, bảng sát thương và vé thông hành. Máu boss, tốc độ mở ô của bot và giá gói quà do tôi đặt.
- **Bốn bảng đua liên máy chủ (905 đến 908):** gacha, lực chiến, Pokédex và nạp. Dữ liệu và quà có sẵn trong game, nhưng bản client chưa đăng ký bốn bảng này nên tôi vá thêm. Đối thủ đến từ ba máy chủ do máy tạo.
- **Tera Raid (mở ở cấp 70):** đội 4 người, 5 sao mỗi lượt, bắt được một Pokémon mỗi đợt. Đợt mới bắt đầu vào thứ Hai và thứ Năm.
- **Boss tấn công (mở ở cấp 55):** boss xuất hiện khi thắng trận trên đường, đánh cùng một đồng đội, có thưởng 5 lần mỗi ngày.

### Các tính năng mở theo cấp và nhiệm vụ

Máy chủ offline của bản gốc báo "chưa làm" với các thao tác này nên chúng không bao giờ mở. Nay chúng mở đúng cấp và đúng bước nhiệm vụ ghi trong game.

- **Nuôi Pokémon:** tẩy tính cách, IV, EV, phẩm chất, sao, thân mật, thức tỉnh, Boss, phiến đá, đồ cầm, Terastallize, Stellar, Dynamax, tăng PP, tiến hóa, đột biến, thả, đặt lại, đổi tên, khóa.
- **Đổi bồi dưỡng (cấp 30):** đổi toàn bộ tiến độ nuôi giữa bản thường và bản Shiny của cùng một loài. Nguyên liệu thức tỉnh được trả lại túi.
- **Nhân vật:** thời trang, danh hiệu, khung ảnh, khung chat, huy hiệu, thành tựu, Pokédex, thú cưỡi, trang trí, đổi tên nhân vật bằng Thẻ đổi tên.
- **Phó bản:** Thủ lĩnh Gym, Tứ thiên vương, Đại hội Liên minh, Ngôi sao Pokémon, Tháp vô tận, phó bản Dynamax, kho báu Eevee, nhiệm vụ hằng ngày và treo thưởng.
- **Vùng hoang dã:** gặp Pokémon theo khu, tìm kiếm, mồi nhử, nước hoa, câu cá, khu săn bắt, hội thi bắt bọ, đá triệu hồi.
- **Đấu hạng với bot:** Giải đấu Thiên vương, Tuyển chọn Thủ lĩnh nhà thi đấu, Đại sảnh danh vọng, Bậc thầy đấu đối kháng, phòng giao lưu, trả lời bách khoa.
- **Victory Road và Sổ biên niên:** giải đấu theo mùa 28 ngày với 6 bậc hạng, nhiệm vụ ngày và tuần, vé thông hành, cửa hàng mùa, hai bảng xếp hạng. Pokémon của hai bên đều về cấp 60. Bỏ vòng cấm chọn vì đối thủ là máy. Cây tài năng không dùng được vì bản game này thiếu dữ liệu, và hai loại nhiệm vụ Mega không được giao vì trận đấu offline chưa có tiến hóa Mega.
- **Trợ lý game (cấp 40):** 7 ngày đầu miễn phí, sau đó dùng vật phẩm gia hạn.

Các giải đấu hạng giữ giờ mở của nhà phát hành: Giải đấu Thiên vương và Tuyển chọn Thủ lĩnh từ 20 đến 22 giờ thứ Hai đến thứ Sáu, vòng loại trực tiếp vào cuối tuần. Bậc thầy đối kháng từ 19 đến 21 giờ thứ Hai đến thứ Sáu trong tuần thi đấu. Trả lời bách khoa từ 10 đến 20 giờ mỗi ngày.

## Bot trong game

99 bot ở máy chủ của bạn sống theo đồng hồ thật, kể cả lúc tắt game (tính bù tối đa 45 ngày).

- **Lớn lên:** mỗi bot có một trong năm kiểu chơi, giờ chơi và ngày nghỉ riêng. Bot bị bỏ xa sẽ lên nhanh hơn, bot vượt quá xa sẽ chậm lại. Một bot là kình địch, luôn cố theo kịp lực chiến của bạn.
- **Đấu trường và giải đấu:** bot tự leo hạng, đánh cả đội phòng thủ của bạn (tối đa 4 lần mỗi ngày), tự tham dự Giải vô địch và đấu trường bang.
- **Bang hội:** bot tự xin vào bang của bạn, đổi bang, góp công, đánh boss bang và lập đội đăng ký đấu trường bang.
- **Đồng đội:** bot nhận lời mời Tera Raid và Boss tấn công, tự báo sẵn sàng, đôi khi rủ bạn đi cùng.
- **Trò chuyện:** bot kể việc vừa làm trong kênh chat, gửi lời kết bạn, nhắn riêng khi thắng bạn ở đấu trường.
- **Tool GM, thẻ Bot:** xem từng bot, tăng sức cho bot, tua thời gian của bot 1 giờ, 1 ngày hoặc 7 ngày, chỉnh tốc độ lớn lên.

Khi đánh chung, trận đấu trên màn hình chỉ có Pokémon của bạn. Phần sức của đồng đội được tính bằng cách giảm máu boss.

## Vẫn đóng

- **Các tính năng nhà phát hành đã bỏ** (mã 116, 129, 138 đến 140, 162, 172, 173, 176, 178, 182, 205, 209, 210). Bảng dữ liệu đặt cấp mở từ 999 trở lên nên người chơi không thể tới.

## Không sửa được từ file APK

1. **Người chơi thật.** Bản này không có máy chủ, nên bạn bè, bang hội, đối thủ và bảng xếp hạng đều do máy tạo.
2. **Thư viện 4 KB trên máy dùng trang nhớ 16 KB.** 18 thư viện là bản dựng sẵn của hãng khác, không dựng lại được. Đã bật chế độ tương thích của Android cho ứng dụng, nhưng chưa có máy 16 KB để thử.
3. **Ảnh tiêu đề `znq_zi_1`** thiếu sẵn trong bản gốc. Ảnh này chỉ dùng ở một sự kiện đã đóng.

## Không phải lỗi

- Shop loại 13 đến 18 và 23 không có danh sách hàng vì là trang nạp và trang thẻ, game mở bằng cửa sổ riêng.

## Còn lại

- Trong nhà thi đấu và hang Dynamax, bạn tự đi tới chỗ thủ lĩnh, game không tự dẫn đường.
- Một huấn luyện viên (mã 8400414) không có đội hình trong dữ liệu game nên chỉ nói chuyện.

## Đã thử

Trên máy tính:

- Từng nhóm tính năng nuôi Pokémon, nhân vật, phó bản, vùng hoang dã, đấu hạng, Victory Road và đổi bồi dưỡng.
- Bot chạy giả lập 30 ngày, bốn bảng liên máy chủ, đủ 5 sao Tera Raid, Boss tấn công có và không có đồng đội.
- Mua hết hàng ở mọi shop có dữ liệu, các gói nạp, giới hạn mua, 7 mốc Thẻ trọn đời, 281 bước nhiệm vụ chính bằng nút bỏ qua của tool GM.

Trên Redmi K80:

- Cài đè bản mới, tiến độ cũ còn nguyên.
- Đăng nhập, menu chính, tool GM (hình, mô tả, kéo icon, dịch chuyển), tự đi qua nhiều khu, nhặt đồ, gặp và bắt Pokémon.
- Trận dọc đường, một huấn luyện viên vừa mở khóa ở Đường 2, đi qua cổng Đường 2 vào Viridian Forest.
- Tiến hóa, nâng sao, tẩy IV, các thẻ nuôi Pokémon, bang hội và boss bang, Boss tấn công cùng bot, nhà thi đấu Sunyshore, mùa giải và vé thông hành, Shop Vàng, Shop trang bị.
- Dấu vết nhà thi đấu, Đĩa ước nguyện, Gacha vô hạn, Kho báu Meowth, Quà 14 ngày, Ưu đãi hôm nay, bảng xếp hạng sự kiện.
- Chữ và khung ở các thẻ của cửa sổ Pokémon, Trợ lý game, bang hội, phòng giao hữu, đấu trường, shop, Gacha, xếp hạng, thành tựu, hộp thư.
- Hội vườn xuân: điểm danh, thắng một lượt lật thẻ và sang lượt 2, bắn pháo hoa, mở lì xì, mua ở cửa hàng, mở gói thẻ album.

Chưa thử trên máy thật, mới thử trên máy tính:

- Trận Giải vô địch thế giới và đấu trường trên không của bang (mở từ 19 giờ).
- Tuyển chọn Thủ lĩnh và Tứ thiên vương (mở theo ngày).
- Đội hình trong phòng giao lưu.
- 47 huấn luyện viên còn lại trong nhóm 48 người vừa mở khóa.
