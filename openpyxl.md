# 개요
파이썬에서 엑셀 파일에 접근, 조작이 가능하게 만든 라이브러리.


# 사용법
## 엑셀 파일 열기

    excel = openpyxl.load_workbook("./fixs.xlsx")

## 시트 접근하기

    # 활성화된 시트 얻기
    sheet = excel.active
    
    # 시트 이름으로 얻기
    sheet = excel[sheetname]

    # 모든 시트 접근하기
    for sheet in excel:
        pass

## 값 얻기

    # cell 번호로 얻기
    value = sheet[row, column].value
