# MIME

## Enum constants

| Constant |  |  |
| --- | --- | --- |
| APPLICATION_ATOM_XML | `MIME` | * XML |
| APPLICATION_EPUB_ZIP | `MIME` | * 전자출판물(Electronic publication) (EPUB) |
| APPLICATION_GZIP | `MIME` | * GZip 압축 아카이브 |
| APPLICATION_JAVA_ARCHIVE | `MIME` | * Java Archive (JAR) |
| APPLICATION_JSON | `MIME` | * JSON 형식 |
| APPLICATION_LD_JSON | `MIME` | * JSON-LD 형식 |
| APPLICATION_MSWORD | `MIME` | * Microsoft 워드 |
| APPLICATION_OCTET_STREAM | `MIME` | * 모든 종류의 이진 데이터 |
| APPLICATION_OGG | `MIME` | * OGG |
| APPLICATION_PDF | `MIME` | * Adobe [휴대용 문서 형식](https://www.adobe.com/acrobat/about-adobe-pdf.html) (PDF) |
| APPLICATION_RTF | `MIME` | * Rich Text Format (RTF) |
| APPLICATION_VND_AMAZON_EBOOK | `MIME` | * 아마존 킨들 전자책 포맷 |
| APPLICATION_VND_APPLE_INSTALLER_XML | `MIME` | * Apple 설치 패키지 |
| APPLICATION_VND_MOZILLA_XUL_XML | `MIME` | * XUL |
| APPLICATION_VND_MS_EXCEL | `MIME` | * Microsoft Excel |
| APPLICATION_VND_MS_FONTOBJECT | `MIME` | * MS Embedded OpenType fonts |
| APPLICATION_VND_MS_POWERPOINT | `MIME` | * Microsoft PowerPoint |
| APPLICATION_VND_OASIS_OPENDOCUMENT_PRESENTATION | `MIME` | * OpenDocument 프레젠테이션 문서 |
| APPLICATION_VND_OASIS_OPENDOCUMENT_SPREADSHEET | `MIME` | * OpenDocument 스프레드시트 문서 |
| APPLICATION_VND_OASIS_OPENDOCUMENT_TEXT | `MIME` | * OpenDocument 텍스트 문서 |
| APPLICATION_VND_OPENXMLFORMATS_OFFICEDOCUMENT_PRESENTATIONML_PRESENTATION | `MIME` | * Microsoft PowerPoint (OpenXML) |
| APPLICATION_VND_OPENXMLFORMATS_OFFICEDOCUMENT_SPREADSHEETML_SHEET | `MIME` | * Microsoft Excel (OpenXML) |
| APPLICATION_VND_OPENXMLFORMATS_OFFICEDOCUMENT_WORDPROCESSINGML_DOCUMENT | `MIME` | * Microsoft 워드 (OpenXML) |
| APPLICATION_VND_RAR | `MIME` | * RAR 아카이브 |
| APPLICATION_VND_VISIO | `MIME` | * Microsoft Visio |
| APPLICATION_X_7Z_COMPRESSED | `MIME` | * [7-zip](https://en.wikipedia.org/wiki/7-Zip) archive |
| APPLICATION_X_ABIWORD | `MIME` | * [AbiWord](https://en.wikipedia.org/wiki/AbiWord) 문서 |
| APPLICATION_X_BZIP | `MIME` | * BZip 아카이브 |
| APPLICATION_X_BZIP2 | `MIME` | * BZip2 아카이브 |
| APPLICATION_X_CDF | `MIME` | * CD 오디오 |
| APPLICATION_X_CSH | `MIME` | * C-셸 스크립트 |
| APPLICATION_X_FREEARC | `MIME` | * 아카이브 문서 (다중 파일 포함) |
| APPLICATION_X_HTTPD_PHP | `MIME` | * Hypertext Preprocessor (Personal Home Page) |
| APPLICATION_X_SH | `MIME` | * Bourne shell script |
| APPLICATION_X_TAR | `MIME` | * Tape Archive (TAR) |
| APPLICATION_XHTML_XML | `MIME` | * XHTML |
| APPLICATION_XML | `MIME` | * XML |
| APPLICATION_ZIP | `MIME` | * ZIP archive |
| AUDIO_3GPP | `MIME` | * [3GPP](https://en.wikipedia.org/wiki/3GP_and_3G2) audio container |
| AUDIO_3GPP2 | `MIME` | * [3GPP2](https://en.wikipedia.org/wiki/3GP_and_3G2) audio container |
| AUDIO_AAC | `MIME` | * AAC 오디오 |
| AUDIO_MIDI | `MIME` | * Musical Instrument Digital Interface (MIDI) |
| AUDIO_MPEG | `MIME` | * MP3 오디오 |
| AUDIO_OGG | `MIME` | * OGG 오디오 |
| AUDIO_OPUS | `MIME` | * Opus 오디오 |
| AUDIO_WAV | `MIME` | * Waveform Audio Format |
| AUDIO_WAVE | `MIME` | * Waveform Audio Format |
| AUDIO_WEBM | `MIME` | * WEBM audio |
| AUDIO_X_MIDI | `MIME` | * Musical Instrument Digital Interface (MIDI) |
| AUDIO_X_PN_WAV | `MIME` | * Waveform Audio Format |
| AUDIO_X_WAV | `MIME` | * Waveform Audio Format |
| FONT_OTF | `MIME` | * OpenType 폰트 |
| FONT_TTF | `MIME` | * TrueType Font |
| FONT_WOFF | `MIME` | * Web Open Font Format (WOFF) |
| FONT_WOFF2 | `MIME` | * Web Open Font Format (WOFF) |
| IMAGE_APNG | `MIME` | * Animated Portable Network Graphics (APNG) |
| IMAGE_AVIF | `MIME` | * AVIF 이미지 |
| IMAGE_BMP | `MIME` | * Windows OS/2 비트맵 그래픽 |
| IMAGE_GIF | `MIME` | * Graphics Interchange Format (GIF) |
| IMAGE_JPEG | `MIME` | * JPEG 이미지 |
| IMAGE_PNG | `MIME` | * Portable Network Graphics |
| IMAGE_SVG_XML | `MIME` | * Scalable Vector Graphics (SVG) |
| IMAGE_TIFF | `MIME` | * Tagged Image File Format (TIFF) |
| IMAGE_VND_MICROSOFT_ICON | `MIME` | * Icon format |
| IMAGE_WEBP | `MIME` | * WEBP image |
| MULTIPART_BYTERANGES | `MIME` | * `multipart/byteranges` MIME 타입은 브라우저에 부분적 응답을 보내는 데 사용됩니다. <br><br> * [206 Partial Content](https://developer.mozilla.org/ko/docs/Web/HTTP/Reference/Status/206) 상태 코드가 전송된 경우, MIME 타입은 문서가 각각의 요청된 범위들 중 하나인 몇 가지 파트들로 구성되어 있음을 알려주기 위해 사용됩니다. <br> 다른 다중부분 타입처럼, [Content-Type](https://developer.mozilla.org/ko/docs/Web/HTTP/Reference/Headers/Content-Type)은 이 조각들을 분리하기 위해 `boundary` 디렉티브를 사용합니다. <br> 각각의 다른 파트들은 문서의 실제 타입을 가진 [Content-Type](https://developer.mozilla.org/ko/docs/Web/HTTP/Reference/Headers/Content-Type) 헤더와 그들이 나타내는 범위를 가진 [Content-Range](https://developer.mozilla.org/ko/docs/Web/HTTP/Reference/Headers/Content-Range)를 지니고 있습니다. |
| MULTIPART_FORM_DATA | `MIME` | * `multipart/form-data`은 브라우저에서 서버로 완성된 [HTML Form](https://developer.mozilla.org/ko/docs/Learn_web_development/Extensions/Forms)의 내용을 전송 시 사용할 수 있습니다. <br><br> * 다중부분 문서 형식으로써, 경계(이중 대시 `'--'` 로 시작되는 문자열)로 구분되어지는 다른 파트들로 구성됩니다. <br> 각 파트는 그 자체로 개체이며 자신만의 HTTP 헤더를 가지는데, 파일 업로드 필드를 위한 헤더로는 [Content-Disposition](https://developer.mozilla.org/ko/docs/Web/HTTP/Reference/Headers/Content-Disposition), [Content-Type](https://developer.mozilla.org/ko/docs/Web/HTTP/Reference/Headers/Content-Type)이 있습니다. |
| TEXT_CALENDAR | `MIME` | * iCalendar format |
| TEXT_CSS | `MIME` | * 종속 스타일 시트 (CSS) |
| TEXT_CSV | `MIME` | * 쉼표로 구분된 값 (CSV) |
| TEXT_HTML | `MIME` | * HyperText Markup Language (HTML) |
| TEXT_JAVASCRIPT | `MIME` | * JavaScript <br><br> * JavaScript 모듈 |
| TEXT_PLAIN | `MIME` | * Text, (일반적으로 [ASCII](https://developer.mozilla.org/ko/docs/Glossary/ASCII) 또는 ISO 8859-n) |
| TEXT_XML | `MIME` | * XML |
| VIDEO_3GPP | `MIME` | * [3GPP](https://en.wikipedia.org/wiki/3GP_and_3G2) video container |
| VIDEO_3GPP2 | `MIME` | * [3GPP2](https://en.wikipedia.org/wiki/3GP_and_3G2) video container |
| VIDEO_MP2T | `MIME` | * MPEG 전송 스트림 |
| VIDEO_MP4 | `MIME` | * MP4 비디오 |
| VIDEO_MPEG | `MIME` | * MPEG 비디오 |
| VIDEO_OGG | `MIME` | * OGG 비디오 |
| VIDEO_WEBM | `MIME` | * WEBM video |
| VIDEO_X_MSVIDEO | `MIME` | * AVI: 오디오 비디오 인터리브(Audio Video Interleave) |

---

## Instance properties

| Propertie |  |  |  |
| --- | --- | --- | --- |
| value | `string` | `readonly` | * `MIME`객체 고유 값 |
| name | `string` | `readonly` | * `MIME`명 |
| ext | `string[]` | `readonly` | * `MIME`확장자 목록 |
| type | `Type` | `readonly` | * `Type`객체 |

---

## Static methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| valueOf |  | `MIME` |  | * `value`를 고유 값으로 가지는 `MIME`객체를 반환한다. |
|  | value | `string` | `require` | * `MIME`객체 고유 값 |
| values |  | `Generator<MIME, void, unknown>` |  | * `MIME`객체에 정의된 `enum`들을 `Generator`객체로 반환한다. |

---

# Type

## Enum constants

| Constant |  |  |
| --- | --- | --- |
| APPLICATION | `Type` | * 다른 타입 중 하나에 명시적으로 속하지 않는, 모든 종류의 이진 데이터입니다. <br> 어떤 방식으로든 실행되거나 해석될 데이터 또는 특정 어플리케이션이나 어플리케이션 범위를 사용해야 하는 이진 데이터 입니다. <br> 일반 이진 데이터(또는 실제 타입을 알 수 없는 이진 데이터)는 `application/octet-stream`입니다. <br> 다른 일반적인 예로는 `application/pdf`, `application/pkcs8` 및 `application/zip`을 들 수 있습니다. <br> [(IANA에서 애플리케이션 타입 레지스트리를 확인하세요)](https://www.iana.org/assignments/media-types/media-types.xhtml#application) |
| AUDIO | `Type` | * 오디오 또는 음악 데이터입니다. <br> 예로는 `audio/mpeg`, `audio/vorbis`를 들 수 있습니다. <br> [(IANA에서 오디오 타입 레지스트리를 확인하세요)](https://www.iana.org/assignments/media-types/media-types.xhtml#audio) |
| EXAMPLE | `Type` | * MIME 타입을 사용하는 방법을 보여주는 예제에서, 자리 표시자로 사용하도록 예약되어 있습니다. <br> 이 타입은 샘플 코드 목록 및 문서 외부에서 사용되어선 안 됩니다. <br> `example`은 하위 타입으로도 사용될 수 있습니다. <br> 예를 들어, 웹에서 오디오 작업과 관련된 경우, MIME 타입 `audio/example`은 해당 타입이 자리 표시자임을 나타내기 위해 사용될 수 있고, 실제 코드를 사용할 때 적절한 타입으로 대체되어야 합니다. |
| FONT | `Type` | * 글꼴/서체 데이터입니다. <br> 일반적인 예로 `font/woff`, `font/ttf` 및 `font/otf`를 들 수 있습니다. <br> [(IANA에서 글꼴 타입 레지스트리를 확인하세요)](https://www.iana.org/assignments/media-types/media-types.xhtml#font) |
| IMAGE | `Type` | * 비트맵과 벡터 정지 이미지를 모두 포함하는 이미지 또는 그래픽 데이터 애니메이션 [GIF](https://developer.mozilla.org/ko/docs/Glossary/GIF) 또는 APNG와 같은 정지 이미지 형식의 애니메이션 버전입니다. <br> 일반적인 예로`image/jpeg`, `image/png` 및 `image/svg+xml`를 들 수 있습니다. <br> [(IANA에서 이미지 타입 레지스트리를 확인하세요)](https://www.iana.org/assignments/media-types/media-types.xhtml#image) |
| MESSAGE | `Type` | * 다른 메시지를 캡슐화하는 메시지입니다. <br> 예를 들어, 데이터의 일부로 전달된 메시지가 포함되어 있는 이메일을 나타내는 데 사용할 수 있거나 또는 마치 여러 메시지인 것럼 매우 큰 메시지를 청크로 나누어 보낼 수 있습니다. <br> 예를 들어, 데이터의 일부로 전달된 메시지가 포함된 이메일을 나타내는 데 사용할 수 있습니다. <br> 또는 마치 여러 메시지인 것처럼 매우 큰 메시지를 청크로 나누어 보낼 수 있습니다. <br> 예를 들면, `message/rfc822` (전달되거나 회신된 메시지 인용) 및 `message/partial`을 포함하여 큰 메시지를 자동으로 작은 메시지로 나누어 수신자가 재조립할 수 있도록 합니다. <br> [(IANA에서 메시지 타입 레지스트리를 확인하세요)](https://www.iana.org/assignments/media-types/media-types.xhtml#message) |
| MODEL | `Type` | * 3D 객체 또는 화면에 대한 모델 데이터입니다. <br> 일반적인 예로 `model/3mf` 및 `model/vrml`를 들 수 있습니다. <br> [(IANA에서 모델 타입 레지스트리를 확인하세요)](https://www.iana.org/assignments/media-types/media-types.xhtml#model) |
| MULTIPART | `Type` | * 개별적으로 서로 다른 MIME 타입을 가질 수 있는 여러 컴포넌트로 구성된 데이터입니다. <br> 예를 들어 `multipart/form-data` ([FormData](https://developer.mozilla.org/ko/docs/Web/API/FormData) API를 사용해 생성된 데이터의 경우) 및 `multipart/byteranges` (defined in [RFC 7233, 섹션 5.4.1](https://datatracker.ietf.org/doc/html/rfc7233#section-5.4.1)에 정의되어 있고 [HTTP](https://developer.mozilla.org/ko/docs/Glossary/HTTP)의 [206](https://developer.mozilla.org/ko/docs/Web/HTTP/Reference/Status/206) "Partial Content"와 함께 사용됩니다. <br> 가져온 데이터는 [Range](https://developer.mozilla.org/ko/docs/Web/HTTP/Reference/Headers/Range) 헤더를 사용하여 전달되는 것과 같이 콘텐츠의 일부일 뿐입니다). <br> [(IANA에서 Multipart 타입 레지스트리를 참조하세요)](https://www.iana.org/assignments/media-types/media-types.xhtml#multipart) |
| TEXT | `Type` | * 사람이 읽을 수 있는 콘텐츠, 소스 코드 또는 쉼표로 구분된 값 (CSV) 형태 데이터와 같은, 텍스트 형식의 데이터를 가지는 텍스트 전용 데이터입니다. <br> 예로는 `text/plain`, `text/csv` 및 `text/html`이 있습니다. <br> [(IANA에서 텍스트 타입 레지스트리를 확인하세요)](https://www.iana.org/assignments/media-types/media-types.xhtml#text) |
| VIDEO | `Type` | * MP4 영화(`video/mp4`)와 같은 비디오 데이터 또는 파일입니다. <br> [(IANA에서 비디오 타입 레지스트리를 확인하세요)](https://www.iana.org/assignments/media-types/media-types.xhtml#video) |

---

## Instance properties

| Propertie |  |  |  |
| --- | --- | --- | --- |
| value | `string` | `readonly` | * `Type`객체 고유 값 |
| name | `string` | `readonly` | * `Type`명 |

---

## Static methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| valueOf |  | `Type` |  | * `value`를 고유 값으로 가지는 `Type`객체를 반환한다. |
|  | value | `string` | `require` | * `Type`객체 고유 값 |
| values |  | `Generator<Type, void, unknown>` |  | * `Type`객체에 정의된 `enum`들을 `Generator`객체로 반환한다. |