from getpass import getpass

COMMON_PASSWORDS = {
    "123456", "12345678", "12345", "111111", "123456789",
    "qwerty", "asdfgh", "zxcvbnm", "password", "admin", "P@s$w0rd"
}

SUBSTITUTIONS = {
    '@': 'a',
    '!': 'i',
    '|': 'i',
    '$': 's',
    '0': 'o'
}

while True:

    # Get username (only English letters, no digits, no spaces, no special chars)
    while True:
        uname = input("Enter your username: ").strip()
        if uname == "":
            print("\nYou did not enter a username!")
            continue
        if not uname.isalpha():
            print("\nUsername must only contain letters (no digits, no spaces, no special characters)!")
            continue
        break

    # Get birth year
    while True:
        birth_year = input("Enter your birth year (YYYY): ").strip()
        if birth_year == "":
            print("\nYou did not enter your birth year!")
            continue
        if len(birth_year) != 4 or not birth_year.isdigit():
            print("\nBirth year must be a 4-digit number!")
            continue
        year_int = int(birth_year)
        if year_int < 1900 or year_int > 2026:
            print("\nBirth year must be between 1900 and 2026!")
            continue
        break

    # Get password
    while True:
        password = getpass("Enter your password: ").strip()
        if password == "":
            print("\nYou did not enter a password!")
            continue
        if ' ' in password:
            print("\nPassword must not contain spaces!")
            continue
        break

    score = 9
    fail_reasons = []
    strengths = []

    has_letter = False
    has_upper = False
    has_special = False

    for ch in password:
        if ch.isalpha():
            has_letter = True
        if ch.isupper():
            has_upper = True
        if ch in "!@$(":
            has_special = True

    # FILTER 1  : len over 8
    if len(password) > 8:
        strengths.append("Length is greater than 8 characters")
    else:
        score -= 1
        fail_reasons.append("Password must be more than 8 characters")

    # FILTER 2 : English letter
    if has_letter:
        strengths.append("Contains at least one English letter")
    else:
        score -= 1
        fail_reasons.append("Password must contain at least one English letter")

    # FILTER 3 : special character
    if has_special:
        strengths.append("Contains one of ! @ $ (")
    else:
        score -= 1
        fail_reasons.append("Must contain one of ! @ $ (")

    # FILTER 4 : uppercase letter
    if has_upper:
        strengths.append("Contains uppercase letter")
    else:
        score -= 1
        fail_reasons.append("Must contain at least one uppercase letter")

    # FILTER 5 : not the same as username
    if password.lower() != uname.lower():
        strengths.append("Password is not the same as username")
    else:
        score -= 1
        fail_reasons.append("Password must not be the same as username")

    # FILTER 6 : swapcase of username
    if password != uname.swapcase():
        strengths.append("Password is not swapcase of username")
    else:
        score -= 1
        fail_reasons.append("Password must not be swapcase of username")

    # FILTER 7 : substitude special chars of uname
    normalized = ""
    for ch in password.lower():
        if ch in SUBSTITUTIONS:
            normalized += SUBSTITUTIONS[ch]
        else:
            normalized += ch

    if normalized != uname.lower():
        strengths.append("Password is not username with substitutions")
    else:
        score -= 1
        fail_reasons.append("Password must not be username with substitutions")

    # FILTER 8 : not common password
    is_common = False
    for p in COMMON_PASSWORDS:
        if password == p:
            is_common = True

    if not is_common:
        strengths.append("Not a common password")
    else:
        score -= 1
        fail_reasons.append("Password must not be a common password")

    # FILTER 9 : birth year in password
    last_two = birth_year[2:]

    contains_year = birth_year in password
    contains_last_two = last_two in password

    if not contains_year and not contains_last_two:
        strengths.append("Password does not include your birth year")
    else:
        score -= 1
        fail_reasons.append("Password must not include your birth year or last two digits")

    if score == 9:
        level = "Very Strong"
    elif score >= 7:
        level = "Strong"
    elif score >= 5:
        level = "Medium"
    else:
        level = "Weak"

    #FINAL RESULTS
    print(f"\nPassword Check Result")
    print(f"Final Score: {score} / 9")
    print(f"Security Level: {level}")

    print(f"\nUsername Entered: {uname}")
    print(f"Birth Year Entered: {birth_year}")
    print(f"Password Entered: {password}")

    print("\nStrengths:")
    for s in strengths:
        print(f"- {s}")

    print("\nFailed Filters:")
    if fail_reasons:
        for f in fail_reasons:
            print(f"- {f}")
    else:
        print("No failed filters. Perfect password!")

    #CONTINUE?
    choice = input("\nCheck another password? (y/n): ")
    if choice.lower() == "n":
        print("passchecker ended.")
        break
