# Ubuntuలో FFmpegతో వీడియో నుంచి ఆడియోను Extract చేయడం

ఈ గైడ్‌లో వీడియో ఫైల్ నుంచి ఆడియోను బయటకు తీయడం, ఒకటి కంటే ఎక్కువ audio tracks ఉన్నప్పుడు track ఎంచుకోవడం, అలాగే DTS, Dolby Atmos, 5.1 వంటి formats‌ను సాధ్యమైనంతవరకు అలాగే ఉంచడం గురించి commands ఉన్నాయి.

> ఇక్కడ “atoms” అంటే **Dolby Atmos** అని భావించాను. మీరు వేరే format గురించి అడిగితే, ఆ format పేరు ఆధారంగా command మారవచ్చు.

## 1. FFmpeg ఇన్‌స్టాల్ చేయడం

```bash
sudo apt update
sudo apt install ffmpeg
```

Version ఉందో చూడండి:

```bash
ffmpeg -version
ffprobe -version
```

## 2. Input ఫైల్‌ను ఎంచుకోవడం

కమాండ్లలో `input.mkv` స్థానంలో మీ వీడియో ఫైల్ పేరు పెట్టండి. ముందుగా ఆ ఫైల్ ఉన్న folder‌కు వెళ్లవచ్చు:

```bash
cd ~/Videos
ls
```

## 3. ఫైల్‌లో ఉన్న audio tracks‌ను పరిశీలించడం

అన్ని stream వివరాలు చూడటానికి:

```bash
ffprobe -hide_banner -i input.mkv
```

Audio streams మాత్రమే చూడటానికి:

```bash
ffprobe -v error \
  -select_streams a \
  -show_entries stream=index,codec_name,profile,channels,channel_layout,sample_rate:stream_tags=language,title \
  -of table input.mkv
```

ఇక్కడ `index` అనేది మొత్తం ఫైల్‌లోని stream index; `-map 0:a:N`లోని `N` మాత్రం audio stream క్రమసంఖ్య (0 నుంచి మొదలు). ఉదాహరణకు `Audio: 0` మొదటి audio track, `Audio: 1` రెండవది.

## 4. మొదటి audio track‌ను అసలు format‌లోనే extract చేయడం

Re-encode చేయకుండా stream‌ను అలాగే copy చేయండి. ఇది వేగంగా ఉంటుంది, అసలు audio quality కూడా మారదు:

```bash
ffmpeg -i input.mkv -map 0:a:0 -vn -c:a copy audio_track_1.mka
```

- `-map 0:a:0`: మొదటి audio track‌ను ఎంచుకుంటుంది.
- `-vn`: video stream‌ను output‌లో పెట్టదు.
- `-c:a copy`: audio‌ను re-encode చేయకుండా అలాగే copy చేస్తుంది.
- `.mka`: అనేక audio codecs‌ను ఉంచగల Matroska audio container.

## 5. అన్ని audio tracks‌ను ఒకే ఫైల్‌లో ఉంచడం

వేర్వేరు languages లేదా commentary tracks ఉన్నప్పుడు, అన్నింటినీ ఒక audio-only ఫైల్‌లో ఉంచండి:

```bash
ffmpeg -i input.mkv -map 0:a -vn -c:a copy all_audio_tracks.mka
```

## 6. ప్రతి audio track‌ను వేర్వేరు ఫైల్‌గా extract చేయడం

ముందుగా `ffprobe`తో track‌ల సంఖ్య, క్రమం చూసి అవసరమైన ప్రతి track‌కు ఈ command నడపండి:

```bash
ffmpeg -i input.mkv -map 0:a:0 -vn -c:a copy audio_track_1.mka
ffmpeg -i input.mkv -map 0:a:1 -vn -c:a copy audio_track_2.mka
ffmpeg -i input.mkv -map 0:a:2 -vn -c:a copy audio_track_3.mka
```

మీ ఫైల్‌లో లేని track నంబర్‌ను ఉపయోగించవద్దు. ఏ track ఏ language‌దో `ffprobe` output‌లోని `language`/`title` tagsతో గుర్తించండి.

## 7. DTS, Dolby Atmos, 5.1 audio ఉంటే

### DTS

DTS track‌ను re-encode చేయకుండా ఉంచడానికి:

```bash
ffmpeg -i input.mkv -map 0:a:0 -vn -c:a copy dts_audio.mka
```

Source DTS codec‌ను మీ output container లేదా player support చేయకపోతే, stream copy విఫలమవవచ్చు లేదా ఆ output‌ను player తెరవకపోవచ్చు. అలాంటప్పుడు codec‌ను మార్చండి (కింద “Convert చేయడం” చూడండి); అలా చేస్తే source DTS bitstream ఇక అలాగే ఉండదు.

### Dolby Atmos

Atmos అనేది audio codec పేరు కాదు; అది codec‌లో మోసుకెళ్లే immersive audio సమాచారం. సాధారణంగా Atmos metadata, Dolby TrueHD లేదా Dolby Digital Plus (E-AC-3/JOC) వంటి bitstream‌లో ఉంటుంది.

Atmos‌ను కాపాడాలంటే, సరైన audio track‌ను ఎంచుకుని **re-encode చేయకుండా copy** చేయండి:

```bash
ffmpeg -i input.mkv -map 0:a:0 -vn -c:a copy atmos_audio.mka
```

ఫైల్‌లోని ఇతర audio tracks‌తో పాటు Atmos track‌నూ ఉంచాలంటే:

```bash
ffmpeg -i input.mkv -map 0:a -vn -c:a copy all_audio_tracks.mka
```

`ffprobe`లో `truehd` లేదా `eac3` కనిపించడం ఒక్కటే Atmos metadata ఉందని నిర్ధారించదు. Source track వివరాలు చూసి, extract చేసిన ఫైల్‌ను కూడా probe చేసి సరిపోల్చండి. Atmos-capable playback chain (player, connection, receiver/soundbar) కూడా అవసరం.

### 5.1 surround

అసలు 5.1 stream/layout‌ను అలాగే ఉంచడానికి stream copy ఉత్తమం:

```bash
ffmpeg -i input.mkv -map 0:a:0 -vn -c:a copy surround_5_1.mka
```

Re-encode అవసరమైతే 6 channels‌ను స్పష్టంగా అడగండి. ఉదాహరణకు AAC 5.1:

```bash
ffmpeg -i input.mkv -map 0:a:0 -vn -c:a aac -b:a 384k -ac 6 surround_5_1.m4a
```

Re-encode చేసినా అసలు Atmos metadata లేదా DTS bitstream అలాగే ఉండదు. `-ac 6` ఆరు channels కోరుతుంది; అది channel layout లేదా Atmos‌ను తిరిగి సృష్టించదు.

## 8. MP3 లేదా WAV‌కు Convert చేయడం

మొదటి audio track‌ను MP3గా మార్చడం:

```bash
ffmpeg -i input.mkv -map 0:a:0 -vn -c:a libmp3lame -q:a 2 audio.mp3
```

WAV (PCM)గా మార్చడం:

```bash
ffmpeg -i input.mkv -map 0:a:0 -vn -c:a pcm_s16le audio.wav
```

సాధారణంగా MP3/WAV కోసం conversion జరుగుతుంది; ఇవి DTS/Atmos source bitstream‌ను అలాగే భద్రపరచే formats కావు. MP3‌ను 5.1/Atmos preservation కోసం ఉపయోగించవద్దు.

## 9. Audio‌ను Convert చేయకుండా container మార్చడం

ఉదాహరణకు, మొదటి track‌ను AACగా copy చేసి `.m4a`లో ఉంచడం:

```bash
ffmpeg -i input.mkv -map 0:a:0 -vn -c:a copy audio.m4a
```

ఈ command source audio AAC‌గా ఉండి, `.m4a` container దాన్ని support చేసినప్పుడే పనిచేస్తుంది. Container మార్చడం codec మార్చడం కాదు; container‌కు సరిపోని codec‌ను copy చేయలేరు. Codec తెలియకపోతే లేదా DTS/Atmos వంటి track‌లను ఉంచాలంటే `.mka` ఉపయోగించడం సాధారణంగా సులభమైన ఎంపిక.

## 10. అనేక వీడియోల నుంచి అన్ని audio tracks‌ను batch‌గా extract చేయడం

ప్రస్తుత folder‌లోని `.mkv` ఫైళ్లకు:

```bash
for f in *.mkv; do
  [ -e "$f" ] || continue
  ffmpeg -i "$f" -map 0:a -vn -c:a copy "${f%.*}_audio.mka"
done
```

`.mp4` ఫైళ్లకు అవసరమైతే `*.mkv`ను `*.mp4`గా మార్చండి. Source ఫైళ్లలో audio track లేకపోతే, ఆ input‌కు FFmpeg error చూపిస్తుంది.

## 11. Extract చేసిన ఫైల్‌ను ధృవీకరించడం

```bash
ffprobe -hide_banner -i audio_track_1.mka
```

Channels/layout‌ను సంక్షిప్తంగా చూడటానికి:

```bash
ffprobe -v error -select_streams a:0 \
  -show_entries stream=codec_name,profile,channels,channel_layout,sample_rate \
  -of default=noprint_wrappers=1 audio_track_1.mka
```

## త్వరిత సూచిక

| అవసరం | Command option |
|---|---|
| మొదటి audio track | `-map 0:a:0` |
| అన్ని audio tracks | `-map 0:a` |
| Video లేకుండా output | `-vn` |
| Codec మార్చకుండా copy | `-c:a copy` |
| 5.1 AAC conversion | `-c:a aac -b:a 384k -ac 6` |
| Atmos/DTS bitstream‌ను కాపాడే ప్రయత్నం | సరైన track‌ను `-c:a copy`తో extract చేయండి |

**గుర్తుంచుకోండి:** అసలు quality, DTS bitstream, Atmos metadata, 5.1 layout‌ను సాధ్యమైనంతవరకు కాపాడాలంటే ముందుగా `ffprobe`తో track‌ను గుర్తించి, `-c:a copy` ఉపయోగించండి. Conversion అవసరమైనప్పుడు మాత్రమే codec మార్చండి.
