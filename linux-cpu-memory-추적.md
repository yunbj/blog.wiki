# pip 로 필요한 python 라이브러리 설치  
pip install psrecord matplotlib                             # local user install  
  
# 모니터링  
psrecord $(pgrep proc-name1) --interval 1 --plot plot1.png  
psrecord $(pgrep proc-name1) --interval 1 --duration 60 --plot plot1.png
