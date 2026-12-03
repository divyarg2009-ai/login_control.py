import time

# Sample user database (username: password)
USERS = {
    "admin": "Cyber@2026",
    "divya": "Secure#123"
}

MAX_ATTEMPTS = 3
LOCKOUT_DURATION = 30  # seconds

# Tracks login state per user: {username: {"attempts": int, "locked_until": float}}
login_tracker = {}

def get_user_state(username):
    if username not in login_tracker:
        login_tracker[username] = {"attempts": 0, "locked_until": 0.0}
    return login_tracker[username]

def login():
    print("\n=== Login Attempt Control System ===")
    username = input("Enter username: ").strip()

    if username not in USERS:
        print("User not found.")
        return

    state = get_user_state(username)
    current_time = time.time()

    # Check if the account is currently locked
    if current_time < state["locked_until"]:
        remaining = int(state["locked_until"] - current_time)
        print(f"Access restricted. Account locked due to too many failed attempts. Try again in {remaining} seconds.")
        return

    # Reset attempts if a previous lockout has expired
    if state["locked_until"] != 0.0 and current_time >= state["locked_until"]:
        state["attempts"] = 0
        state["locked_until"] = 0.0

    password = input("Enter password: ").strip()

    if password == USERS[username]:
        print(f"Login successful! Welcome, {username}.")
        state["attempts"] = 0  # Reset counter on successful login
    else:
        state["attempts"] += 1
        attempts_left = MAX_ATTEMPTS - state["attempts"]

        if attempts_left > 0:
            print(f"Incorrect password. {attempts_left} attempt(s) remaining.")
        else:
            state["locked_until"] = time.time() + LOCKOUT_DURATION
            print(f"Maximum attempts reached! Account locked for {LOCKOUT_DURATION} seconds.")

def main():
    while True:
        print("\n1. Login\n2. Exit")
        choice = input("Select an option (1/2): ").strip()
        if choice == "1":
            login()
        elif choice == "2":
            print("Exiting system.")
            break
        else:
            print("Invalid option. Please enter 1 or 2.")

if __name__ == "__main__":
    main()
