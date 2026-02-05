# code2.py 실행 및 export_to_sql 연계 가이드

## 1) 목적
`code2.py`로 적층 그룹 결과(`result/grouped(YYYYMMDD_HHMMSS).txt`)를 생성한 뒤,
`export_to/export_to_sql.py`가 result 폴더의 최신 txt를 자동으로 읽어
SQL 파일로 변환하는 전체 과정을 정리합니다. sql 파일 업로드 전에 xlsx 형식으로 변환하여 데이터가 올바르게 입력되었는지 먼저 확인해주세요.

---

## 2) 폴더 구조
```
stack-code2/
├─ code2.py
├─ pkl/
│  └─ BATCH_20260129_161623_VPKO.pkl
├─ result/
│  └─ grouped(YYYYMMDD_HHMMSS).txt
└─ export_to/
   └─ export_to_sql.py
```

---

## 3) code2.py 실행 → result txt 생성
1. `code2.py`에서 입력 pkl 경로가 올바른지 확인합니다. pkl 경로 안에 선우 씨에게 받은 .pkl 모델이 반드시 존재해야 합니다.
2. 실행:
```
python code2.py
```
3. 실행 후 `result/` 폴더에 다음과 같은 파일이 생성됩니다.
```
grouped(YYYYMMDD_HHMMSS).txt 로 날짜와 array가 담긴 text가 생성됩니다.
```

---

## 4) export_to_sql.py가 최신 result txt 자동 사용
`export_to/export_to_sql.py`는 `result/` 폴더의 가장 최신 txt를 자동으로 선택합니다. - 나중에 입력일시 입력하면 그 .txt 파일 뽑아내게 할 수 있습니다.

동작 요약:
- `result` 폴더 내 `.txt` 목록 수집
- `os.path.getmtime` 기준 최신 파일 선택
- 해당 파일을 SQL로 변환

---

## 5) export_to_sql.py 실행
```
python export_to/export_to_sql.py
```

실행 결과:
- 최신 `grouped(YYYYMMDD_HHMMSS).txt` 기반으로
- 동일 이름의 `.sql` 파일이 생성됩니다.

예시: - result 폴더에 .txt 아래 같은 이름의 sql이 생성됩니다.
```
result/
├─ grouped(20260129_170803).txt
└─ grouped(20260129_170803).sql
```

---

## 6) 주의사항
- `pkl` 파일이 리스트(list)로 저장된 경우, `export_to_sql.py`에서 `DataFrame`으로
  변환하도록 처리되어 있어야 합니다.
- HeidiSQL(MySQL/MariaDB)에서는 `BEGIN TRANSACTION` 대신
  `START TRANSACTION`을 권장합니다. - 이것도 수정했습니다. 잘 되더라구요.

---

## 7) 요약 워크플로우
1. `python code2.py`
2. `result/` 최신 `grouped(...).txt` 생성 확인
3. `python export_to/export_to_sql.py`
4. `result/`에 동일 이름의 `.sql` 생성 확인
5. 받아가신 코드에서 개인 취향에 따라 plot을 설정하여 시각화를 진행할 수 있습니다.

## 8) check.py
1. 대용량 파일은 code2.py를 실행하기 전에 check.py를 통해 무결성 검사를 먼저 하는 것을 권장합니다.
