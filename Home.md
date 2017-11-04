import random

project_type = ['A','AA','AAA']

a_income_table = {'bomb' : 0, '1star' : 5,'2star' : 10, "3star" : 15}
aa_income_table = {'bomb' : 5,'1star' : 10,'2star' : 17, "3star" : 24}
aaa_income_table = {'bomb' : 10,'1star' : 25,'2star' : 35, "3star" : 45}

a_prestige_table = {'bomb' : 0,'1star' : 5,'2star' : 10, "3star" : 20}
aa_prestige_table = {'bomb' : 5,'1star' : 10,'2star' : 15, "3star" : 25}
aaa_prestige_table ={'bomb' : 10,'1star' : 15,'2star' : 20, "3star" : 30}

d4 = { 1 : 'bomb', 2 : '1star', 3 : '1star', 4 : '2star'}
d6 = { 1 : 'bomb', 2 : '1star', 3 : '1star', 4 : '2star', 5 : '2star', 6 : '3star'}
d8 = { 1 : 'bomb', 2 : '1star', 3 : '1star', 4 : '2star', 5 : '2star', 6 : '2star', 7 : '2star', 8 : '3star'}

dice = {'d4' : d4,'d6' : d6,'d8' : d8}

dice_prestige_table = {'A': a_prestige_table,'AA': aa_prestige_table,'AAA' : aaa_prestige_table}

dice_income_table = {'A': a_income_table,'AA': aa_income_table,'AAA' : aaa_income_table}
prog_run = True
gametype = None
income_die = None
prestige_die = None
#Roll Income Function
def roll_income_die():
    income_table = dice_income_table[gametype]
    if income_die == 'd4':
        income_roll = random.choice(list(d4.keys()))
        print('Your Income Roll with the %s is ' % (income_die)+ str(income_roll))
        print('The result of the Income Roll with the %s is ' % (income_die) + str(d4[income_roll]))
        print('Your Income for the %s Project is ' % (gametype) +str(income_table[d4[income_roll]]))
    elif income_die == 'd6':
        income_roll = random.choice(list(d6.keys()))
        print('Your Income Roll with the %s is ' % (income_die)+ str(income_roll))
        print('The result of the Income Roll with the %s is ' % (income_die) + str(d6[income_roll]))
        print('Your Income for the %s Project is ' % (gametype) +str(income_table[d6[income_roll]]))
    elif income_die == 'd8':
        income_roll = random.choice(list(d8.keys()))
        print('Your Income Roll with the %s is ' % (income_die)+ str(income_roll))
        print('The result of the Income Roll with the %s is ' % (income_die) + str(d8[income_roll]))
        print('Your Income for the %s Project is ' % (gametype) +str(income_table[d8[income_roll]]))
    else :
        print('Ruh-Roh!')
#Roll Prestige Function    
def roll_prestige_die():
    prestige_table = dice_prestige_table[gametype]
    if prestige_die == 'd4':
        prestige_roll = random.choice(list(d4.keys()))
        print('Your Prestige Roll with the %s is ' % (prestige_die) + str(prestige_roll))
        print('The result of the Prestige Roll with the %s is ' % (prestige_die) + str(d4[prestige_roll]))
        print('Your Prestige for the %s Project is ' % (gametype) +str(prestige_table[d4[prestige_roll]]))
    elif prestige_die == 'd6':
        prestige_roll = random.choice(list(d6.keys()))
        print('Your Prestige Roll with the %s is ' % (prestige_die) + str(prestige_roll))
        print('The result of the Prestige Roll with the %s is ' % (prestige_die) + str(d6[prestige_roll]))
        print('Your Prestige for the %s Project is ' % (gametype) +str(prestige_table[d6[prestige_roll]]))
    elif prestige_die == 'd8':
        prestige_roll = random.choice(list(d8.keys()))
        print('Your Prestige Roll with the %s is ' % (prestige_die) + str(prestige_roll))
        print('The result of the Prestige Roll with the %s is ' % (prestige_die) + str(d8[prestige_roll]))
        print('Your Prestige for the %s Project is ' % (gametype) +str(prestige_table[d8[prestige_roll]]))
    else :
        print('What are we gonna do now?')
#Start of Program
def Dice_Roller():
    gametype = None
    while gametype not in project_type:
        gametype = (raw_input('Enter Game Type (A, AA, AAA) : ').upper())
    if gametype == 'A':
        income_die =(raw_input('Select Die for Income Roll (d4, d6, d8) : ').lower())
        while income_die not in dice.keys():
            income_die =(raw_input('Select Die for Income Roll (d4, d6, d8) : ').lower())
        prestige_die =(raw_input('Select Die for Prestige Roll (d4, d6, d8) : ').lower())
        while prestige_die not in dice.keys():
            prestige_die =(raw_input('Select Die for Prestige Roll (d4, d6, d8) : ').lower())
        roll_income_die()
        roll_prestige_die()
    elif gametype == 'AA':
        income_die = (raw_input('Select Die for Income Roll (d4, d6, d8) : ').lower())
        while income_die not in dice.keys():
            income_die = (raw_input('Select Die for Income Roll (d4, d6, d8) : ').lower())
        prestige_die = (raw_input('Select Die for Prestige Roll (d4, d6, d8) : ').lower())
        while prestige_die not in dice.keys():
            prestige_die = (raw_input('Select Die for Prestige Roll (d4, d6, d8) : ').lower())
        roll_income_die()
        roll_prestige_die()
    elif gametype == 'AAA':
        income_die = (raw_input('Select Die for Income Roll (d4, d6, d8) : ').lower())
        while income_die not in dice.keys():
            income_die = (raw_input('Select Die for Income Roll (d4, d6, d8) : ').lower())
        prestige_die = (raw_input('Select Die for Prestige Roll (d4, d6, d8) : ').lower())
        while prestige_die not in dice.keys():
            prestige_die = (raw_input('Select Die for Prestige Roll (d4, d6, d8) : ').lower())
        roll_income_die()
        roll_prestige_die()
    else :
        print('Wowzers, life is hard.')

def program_reset():
    game_reset = False
    while game_reset == False:
        reset = ((raw_input('New Project? Y or N : ')).upper())
        if reset == 'Y':
            Dice_Roller()
            program_reset()
        elif reset == 'N':
            print('Program ran and will now exit')
            print('Thank you for blowing up our servers, good day.')
            exit
        else:
            program_reset()

program_reset()


#End of Program