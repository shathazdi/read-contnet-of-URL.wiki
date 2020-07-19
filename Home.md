import requests


H =requests.get('https://thmanyah.com')

print (H.text)
file = open("url Data.txt","w") 
file.write(H.text) 
 
 
file.close()