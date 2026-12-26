# 피클 미디어 원본 영상 파일 요청 (압축해서)

조각 나눠서도 안 올라간다고 해서 방법을 바꿉니다.

각 원본 mp4를 다시 인코딩해서 **파일 하나가 35MB 이하**가 되게 줄여서 `videos/유튜브ID.mp4`로 올려주세요.
- 해상도는 854x480이면 충분합니다. (나만의 유튜브 웹 재생용)
- 예: ffmpeg -i 원본.mp4 -vf scale=854:480 -c:v libx264 -crf 28 -preset medium -c:a aac -b:a 96k -movflags +faststart 유튜브ID.mp4
- 35MB를 넘으면 crf를 30~32로 올려서 맞춰주세요.

대상 9개:
zw4fvk_eNP8, S-Zm2j5A5SE, L_gNE_thtco, 30ZTCE2R8Ew, 3HFfi02W5aw, HpbKgVpWT1E, LozBoj04vbg, 2YgCp_skq7g, dpmoV0OvAN8

올린 뒤 `videos/목록.md`에 파일별 용량을 적어주세요.
