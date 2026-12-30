# AI Agent · Tool Calling · MCP 실습 답안

강의 실습 노트북 8개의 풀이와 실행 결과입니다.

| 장 | 주제 |
|---|---|
| 1장 1강 | AI Agent의 개념과 활용 |
| 1장 2강 | Agent 구조와 업무 흐름 설계 |
| 2장 1강 | Tool Calling의 개념과 구조 |
| 2장 2강 | Tool Calling을 활용한 데이터 연동 |
| 3장 1강 | MCP의 개념과 구조 |
| 3장 2강 | MCP를 활용한 외부 도구 연동 |
| 4장 1강 | 단일 Agent 기반 업무 자동화 |
| 4장 2강 | Agent 실행 결과 검증과 개선 |

## 다시 실행하려면

강의에서 제공한 데이터는 이 저장소에 없습니다. 제공 자료의 압축을 풀어 아래 폴더를 노트북 옆에 둡니다.

- `01_Ch1-3_Online_Retail`
- `02_Ch2-2_Open_Meteo`
- `03_Ch4_Olist`

Python 3.12에서 실행했습니다. 3장 2강은 Node.js 24 이상과 `npx`가 필요합니다.

```powershell
uv pip install "mcp==2.3.0" "openai>=2" "openai-agents==0.27.0" pandas requests python-dotenv typing-extensions ipykernel
```

모든 노트북에 OpenAI API를 호출하는 셀이 있어 비용이 발생합니다. 키는 `.env`에만 두고 저장소에 올리지 않습니다.

4장 2강의 보고서 승인 단계는 작성자의 위임을 받아 AI 도우미(Claude)가 검토하고 입력했습니다.
