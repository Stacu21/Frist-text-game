import time

# ================= PĘTLA GŁÓWNA GRY ================

    # ===== START =====

print("Budzisz sie w mrocznym lesie...")
time.sleep(1)
print("Masz 100 punktow zycia.")
time.sleep(0.5)
print("Wyruszasz w podroz w nieznane, szukajac skarbow , przygod itd....")
time.sleep(0.8)
print("Widzisz przed skrzyrzowanie i musisz podjac decyzje , któredy pojdziesz. Ta decyzja moze odmienic Twoje zycie...")
time.sleep(1)
print("Mozesz pojsc w lewo, w prawo lub prosto. Wybierz dobrze... ")
wybor = input('Ktora droge wybierasz? ("prosto", "prawo", "lewo")')
       
    # ===== WYBOR DROGI (z walidacją!) =====
if wybor == "prosto":
    print("Spotykasz wiesniakow z dziwną propozycją...")
    
  while True:
        decyzja1 = input("Przyjmujesz ich zlecenie czy idziesz dalej? (przyjmuje/ide dalej) ").lower()
        if decyzja1 in ["przyjmuje","ide dalej"]:
            break
        else:
            print("Musisz zdecydować raz jeszcze...")
    
   if decyzja1 == "przyjmuje":
        print("Wchodzisz do ciemnego lasu...")
        while True:
           decyzja2 = input("Idziesz dalej czy uciekasz? (szukam dalej/uciekam) ").lower()
                if decyzja2 in ["szukam dalej","uciekam"]:
                    break
                else:
                    print("Wybierz poprawnie!")
        
   if decyzja2 == "szukam dalej":
            zycie -= 50
            monety += 600
            print(f"Brawo, pokonałeś wilka! Zycie: {zycie}, monety: {monety}")
        elif decyzja2 == "uciekam":
            print("Uciekasz i przeżywasz, ale tracisz szansę na nagrodę...")
while True:            
    if kupno == "uciekam":
        print("Po dluzszej drodze docierasz od sklepu w kotrym mozesz kupic miksture leczenia za 300 moenty , kupujesz czy nie ?"):
        kupno = input("Kupujesz za 300 monet ? czy nie ?"):
            if kupno == "tak"
            zycie += 50
            moenty -= 300
            print(f"odsykales {zycie} ale masz {monety} monet")
