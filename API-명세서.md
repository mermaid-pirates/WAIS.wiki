| Index | Method | URL | Description |  |
|---|---|---|---|---|
| 1 | GET | /?url={url} | target url 요청 |  |
| 2 | POST | /style/color | 색상변경모드<br>style_change<br>original : 원본 모드<br>dark : 다크 모드<br>color_weakness : 색약 모드<br>high_contrast : 고대비 모드 | { <br>url : string;<br>style_change : string; <br>html_data : string; <br>} |
| 3 | POST | /style/text | 글자크기<br>style_change: text_size | { <br>style_change: string; <br>text_size: int; <br>} |