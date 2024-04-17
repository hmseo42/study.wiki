# 환자 데이터 로드
- Patient List Popup
  - Upperbar
    - Title , Close Button

  - Content 
    - Search Area 
      - Search Text , Search Input Field
      - Study Period Text , Study Period Dropdown - Click 시 Dropdown List 생성, label 클릭 이벤트 직접 참조 (기간에 따른 환자 정보 불러오기)
      - Search Button (Inspector 참조를 통한 highlighted , pressed sprite 변경)

    - List View Area 
      - StudyListView
        - viewPort 이전에 SceneController.cs 를 통해 AddListener 하여 patient List 클릭 시 OnSeriesSelect_PatientListPopup 에서 LoadDicom 을 통해 정보 불러오기 과정 존재 
      - SeriesListView
      - 