# Study-App
App for Study
import time
from IPython.display import clear_output

# 윤하의 컴활 1급 PDF 핵심 내용을 추출해서 정리했어!
data = [
    # 001 바로 가기 키
    {"q": "바로 가기 키 (Alt+F4)", "desc": "실행 중인 창(Window)이나 앱을 종료함", "ans": "종료"},
    {"q": "바로 가기 키 (Alt+Esc)", "desc": "현재 실행 중인 앱들을 순서대로 전환함", "ans": "전환"},
    {"q": "바로 가기 키 (Ctrl+Esc)", "desc": "시작 메뉴를 표시함", "ans": "시작"},
    {"q": "바로 가기 키 (Windows+A)", "desc": "알림 센터를 실행함", "ans": "알림"},
    
    # 002 작업 표시줄 - 가상 데스크톱
    {"q": "가상 데스크톱", "desc": "시스템을 재시작하더라도 가상 데스크톱은 제거되지 않고 남아 있다.", "ans": "제거"},
    {"q": "가상 데스크톱 삭제", "desc": "가상 데스크톱을 제거하면 작업 중이던 앱은 이전 데스크톱으로 이동된다.", "ans": "이전"},
    
    # 004 폴더 옵션
    {"q": "폴더 옵션", "desc": "알려진 파일 형식의 파일 확장명 표시 여부를 지정한다.", "ans": "확장명"},
    {"q": "폴더 옵션(색인)", "desc": "시스템 파일을 검색할 때 색인의 사용 여부를 지정한다.", "ans": "색인"},
    
    # 005 파일/폴더 복사 및 이동
    {"q": "파일 복사 (같은 드라이브)", "desc": "Ctrl을 누른 상태에서 마우스로 드래그 앤 드롭", "ans": "Ctrl"},
    {"q": "파일 이동 (다른 드라이브)", "desc": "Shift를 누른 상태에서 마우스로 드래그 앤 드롭", "ans": "Shift"},
    {"q": "파일 복사 (다른 드라이브)", "desc": "그냥 마우스로 드래그 앤 드롭하면 복사된다.", "ans": "복사"},
    
    # 추가 핵심 개념
    {"q": "휴지통", "desc": "USB 메모리에 저장된 파일을 삭제하면 휴지통에 보관되지 않고 즉시 삭제된다.", "ans": "즉시"},
    {"q": "바로 가기 아이콘(LNK)", "desc": "원본 파일의 위치 정보를 가지고 있으며 확장자는 .LNK 이다.", "ans": "LNK"},
    {"q": "레지스트리", "desc": "컴퓨터에 설치된 하드웨어와 소프트웨어의 실행 정보를 한데 모아 관리하는 데이터베이스", "ans": "레지스트리"}
]

def run_study():
    print("🎯 윤하의 컴활 1급 필기 정복 시작!")
    time.sleep(2)
    
    for i, item in enumerate(data):
        # 1단계: 암기
        clear_output()
        print(f"========================================")
        print(f"📖 STEP 1: 외워보자! ({i+1}/{len(data)})")
        print(f"========================================")
        print(f"\n[분류] {item['q']}")
        print(f"[내용] {item['desc']}")
        print(f"\n💡 정답 키워드: '{item['ans']}'")
        print(f"========================================\n")
        
        for sec in range(7, 0, -1): # 학습 시간 7초 (원하면 숫자를 키워!)
            print(f"⏳ {sec}초 뒤 퀴즈 시작...", end="\r")
            time.sleep(1)

        # 2단계: 퀴즈
        clear_output()
        quiz_text = item['desc'].replace(item['ans'], " [ ??? ] ")
        print(f"========================================")
        print(f"❓ STEP 2: 빈칸을 채워봐!")
        print(f"========================================")
        print(f"\n[문제] {item['q']}")
        print(f"[지문] {quiz_text}")
        print(f"----------------------------------------")
        
        user_input = input("👉 정답 입력: ")
        
        if user_input.strip() == item['ans']:
            print("\n✅ 정답! 역시 윤하야!")
        else:
            print(f"\n❌ 아까비! 정답은 '{item['ans']}'")
        
        print("\n(3초 뒤 다음 문제로...)")
        time.sleep(3)

    clear_output()
    print("🎊 대단해! 오늘 준비한 분량을 모두 마쳤어!")
    print("드라이브에 저장해두고 내일 또 복습하자!")

run_study()
