import random

LOW, HIGH, ROUNDS = 1, 100, 3


class Player:
    """Base class for both guessers."""

    def __init__(self, name):
        self.name = name
        self.score = 0

    def make_guess(self):
        raise NotImplementedError


class Guesser(Player):
    def make_guess(self):
        while True:
            try:
                guess = int(input(f"{self.name}, enter your guess ({LOW}-{HIGH}): "))
            except ValueError:
                print("Please enter a whole number.")
                continue
            if LOW <= guess <= HIGH:
                return guess
            print(f"Number must be between {LOW} and {HIGH}.")


class OpponentGuesser(Player):
    def make_guess(self):
        guess = random.randint(LOW, HIGH)
        print(f"{self.name} guessed: {guess}")
        return guess


class Umpire:
    def __init__(self):
        self._secret = random.randint(LOW, HIGH)

    def verify(self, players_and_guesses):
        """Return the closest player, or None for a tie."""
        print(f"\nCorrect number: {self._secret}")
        (p1, g1), (p2, g2) = players_and_guesses
        d1, d2 = abs(self._secret - g1), abs(self._secret - g2)
        if d1 == d2:
            return None
        return p1 if d1 < d2 else p2


def start_game():
    player = Guesser("Player")
    opponent = OpponentGuesser("Computer")

    for round_no in range(1, ROUNDS + 1):
        print(f"\n========== ROUND {round_no} ==========")
        umpire = Umpire()
        # Human guesses first; the computer's guess is random, so order gives no edge
        guesses = [(p, p.make_guess()) for p in (player, opponent)]
        winner = umpire.verify(guesses)

        if winner:
            winner.score += 1
            print(f"{winner.name} wins this round!")
        else:
            print("Round is a tie!")

        print(f"Score: {player.name} {player.score} - {opponent.score} {opponent.name}")

    print("\n========== FINAL RESULT ==========")
    if player.score == opponent.score:
        print("Match draw!")
    else:
        print(f"{max(player, opponent, key=lambda p: p.score).name} is the winner!")


if __name__ == "__main__":
    start_game()
