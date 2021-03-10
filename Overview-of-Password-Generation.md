NOTE: please consider merging this into https://github.com/lesspass/lesspass/wiki/Password-Generation-Specification



### calc entropy in hex


    hex_entropy = pbkdf2({masterPassword}, {site} + {login} + {counter}, iterations=100 000, keylen=32Bytes, digest=sha256)
    hex_entropy = 03948309b088a53cdea276fa32a05988e9a6f2b57ef80aec664f668789b37711


### convert entropy into big integer

 
    entropy = 1.6193363013391256e+75

 
### get pool of chars based on rules (order: `lowercase + uppercase + numbers + symbols`)

  
    lowercase + uppercase == "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
    numbers + symbols == "0123456789!\"#$%&'()*+,-./:;<=>?@[\\]^_`{|}~"


### consume entropy
 
long division between entropy and length of pool of chars. It gives us quotient and a remainder. Remainder is always between 0 and length of pool of chars. We use it as an index in pool of chars for the first letter of our generated password.  
 

    entropy / pool_of_chars.length = quotient_1 + remainder_1
    first_char = pool_of_chars[remainder_1]


the new quotient is used again to get the second letter


    quotient_1 / pool_of_chars.length = quotient_2 + remainder_2
    second_char = pool_of_chars[remainder_2]
    ...


consume entropy until we reach expected password length minus number of rules.


    partial_generated_password = first_char + second_char + ...
 
 
### get one char per rule
 
We want to ensure generated password contains at least one char in every rules.


    rules == numbers + symbols
    quotient_n / numbers.length = quotient_n1 + remainder_n1
    number_to_add = numbers[remainder_n1]
     
    quotient_n1 / symbols.length = quotient_n2 + remainder_n2
    symbols_to_add = symbols[remainder_n2]

    one_char_per_rule = number_to_add + symbols_to_add


insert randomly `one_char_per_rule` into `partial_generated_password`. For every char in `one_char_per_rule`, do the long division between last quotient and generated password length. Use remainder as a position for char's insertion.


    quotient_n2 /  partial_generated_password.length = quotient_n3 + remainder_n3
    new_generated_password = partial_generated_password[0:remainder_n3] + one_char_per_rule[0] + partial_generated_password[remainder_n3:]
    
    quotient_n3 / new_generated_password.length = quotient_n4 + remainder_n4
    last_generated_password = new_generated_password[0:remainder_n4] + one_char_per_rule[1] + new_generated_password[remainder_n4:]
     

    
### Example
    
    site: lesspass.com
    login: contact@lesspass.com
    masterPassword: password
    counter: 1
    rules: [ "lowercase", "uppercase", "numbers" ]

pool_of_chars

    abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789
    
hex_entropy

    03948309b088a53cdea276fa32a05988e9a6f2b57ef80aec664f668789b37711

entropy

    1.6193363013391256e+75
    
consume entropy

    1.6193363013391256e+75 \ 62 = 2.611832744095364e+73 + 11
    pool_of_chars[11] = l
    l
    2.611832744095364e+73 \ 62 = 4.212633458218329e+71 + 5
    lf
    4.212633458218329e+71 \ 62 = 6.79457009390053e+69 + 36
    lfK
    6.79457009390053e+69 \ 62 = 1.0958984022420211e+68 + 58
    lfK6
    1.0958984022420211e+68 \ 62 = 1.767578068132292e+66 + 1
    lfK6b
    1.767578068132292e+66 \ 62 = 2.8509323679553095e+64 + 46
    lfK6bU
    2.8509323679553095e+64 \ 62 = 4.598278012831145e+62 + 7
    lfK6bUh
    4.598278012831145e+62 \ 62 = 7.416577440050234e+60 + 16
    lfK6bUhq
    7.416577440050234e+60 \ 62 = 1.1962221677500377e+59 + 17
    lfK6bUhqr
    1.1962221677500377e+59 \ 62 = 1.929390593145222e+57 + 32
    lfK6bUhqrG
    1.929390593145222e+57 \ 62 = 3.1119203115245514e+55 + 40
    lfK6bUhqrGO
    3.1119203115245514e+55 \ 62 = 5.019226308910567e+53 + 29
    lfK6bUhqrGOD
    5.019226308910567e+53 \ 62 = 8.095526304694463e+51 + 43
    lfK6bUhqrGODR
    
one char per rule

    8.095526304694463e+51 \ 26 = 3.113663963344024e+50 + 12
    m
    3.113663963344024e+50 \ 26 = 1.1975630628246248e+49 + 14
    O
    1.1975630628246248e+49 \ 10 = 1.1975630628246246e+48 + 3
    3
    charsToAdd: mO3
    
insert string pseudo randomly `mO3` in `lfK6bUhqrGODR`

    1.1975630628246246e+48 \ 13 = 9.212023560189422e+46 + 5
    lfK6b + m + UhqrGODR
    9.212023560189422e+46 \ 14 = 6.58001682870673e+45 + 0
    O + lfK6bmUhqrGODR
    6.58001682870673e+45 \ 15 = 4.386677885804486e+44 + 5
    OlfK6 + 3 + bmUhqrGODR
    
generated password: `OlfK63bmUhqrGODR`