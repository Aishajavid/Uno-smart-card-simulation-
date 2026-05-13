#include <iostream>
#include <vector>
#include <stack>
#include <cstdlib>
#include <ctime>

using namespace std;

struct Card {

    string color;
    string value;
};

string toLower(string s) {

    for (char &c : s)
        c = tolower(c);

    return s;
}

class Player {

public:

    string name;

    vector<Card> hand;

    bool isBot;

    Player(string n, bool bot) {

        name = n;

        isBot = bot;
    }

    void addCard(Card c) {

        hand.push_back(c);
    }

    bool hasWon() {

        return hand.empty();
    }

    void showCards() {

        cout << "\n" << name << " Cards:\n";

        for (int i = 0; i < hand.size(); i++) {

            cout << i + 1
                 << ". "
                 << hand[i].color
                 << " "
                 << hand[i].value
                 << endl;
        }
    }
};

class UNOGame {

private:

    vector<Card> deck;

    stack<Card> discard;

    vector<Player> players;

    vector<string> chat;

    int current = 0;

    int direction = 1;

    bool skipTurn = false;

    int pendingDraw = 0;

    string pendingType = "";

    string wildColor = "None";

public:

    UNOGame(vector<Player> p) {

        players = p;

        createDeck();

        shuffleDeck();

        distributeCards();

        Card first;

        do {

            first = drawCard();

        } while (

            first.value == "Wild" ||
            first.value == "+4" ||
            first.value == "+2" ||
            first.value == "Skip" ||
            first.value == "Reverse"
        );

        discard.push(first);

        wildColor = first.color;

        cout << "\nStarting Card: "
             << first.color
             << " "
             << first.value
             << endl;
    }

    // =========================
    // CREATE DECK
    // =========================

    void createDeck() {

        string colors[] = {
            "Red",
            "Blue",
            "Green",
            "Yellow"
        };

        string values[] = {
            "0","1","2","3","4",
            "5","6","7","8","9",
            "Skip","Reverse","+2"
        };

        for (int i = 0; i < 4; i++) {

            for (int j = 0; j < 13; j++) {

                deck.push_back({
                    colors[i],
                    values[j]
                });
            }
        }

        // +4 Wild
        for (int i = 0; i < 4; i++) {

            deck.push_back({
                "Wild",
                "+4"
            });
        }

        // Wild
        for (int i = 0; i < 4; i++) {

            deck.push_back({
                "Wild",
                "Wild"
            });
        }
    }

    // =========================
    // SHUFFLE
    // =========================

    void shuffleDeck() {

        srand(time(0));

        for (int i = 0; i < deck.size(); i++) {

            swap(
                deck[i],
                deck[rand() % deck.size()]
            );
        }
    }

    // =========================
    // DRAW CARD
    // =========================

    Card drawCard() {

        if (deck.empty()) {

            cout << "Deck Empty!\n";

            exit(0);
        }

        Card c = deck.back();

        deck.pop_back();

        return c;
    }

    // =========================
    // DISTRIBUTE
    // =========================

    void distributeCards() {

        for (int i = 0; i < 7; i++) {

            for (auto &p : players) {

                p.addCard(drawCard());
            }
        }
    }

    // =========================
    // VALID CARD CHECK
    // =========================

    bool valid(Card c, Card top) {

        if (c.color == "Wild")
            return true;

        if (top.color == "Wild") {

            return (
                c.color == wildColor
            );
        }

        return (

            c.color == top.color ||

            c.value == top.value
        );
    }

    // =========================
    // CHOOSE COLOR
    // =========================

    string chooseColor(Player &p) {

        // BOT COLOR AI
        if (p.isBot) {

            int red = 0;
            int blue = 0;
            int green = 0;
            int yellow = 0;

            for (auto c : p.hand) {

                if (c.color == "Red")
                    red++;

                else if (c.color == "Blue")
                    blue++;

                else if (c.color == "Green")
                    green++;

                else if (c.color == "Yellow")
                    yellow++;
            }

            int mx = max(
                red,
                max(blue, max(green, yellow))
            );

            if (mx == red)
                return "Red";

            else if (mx == blue)
                return "Blue";

            else if (mx == green)
                return "Green";

            return "Yellow";
        }

        // HUMAN COLOR
        string col;

        while (true) {

            cout << "Choose Color "
                 << "(Red/Blue/Green/Yellow): ";

            cin >> col;

            col = toLower(col);

            if (col == "red")
                return "Red";

            else if (col == "blue")
                return "Blue";

            else if (col == "green")
                return "Green";

            else if (col == "yellow")
                return "Yellow";

            else
                cout << "Invalid Color!\n";
        }
    }
 // =========================
    // APPLY SPECIAL EFFECTS
    // =========================

    void apply(Card c, Player &p) {

        // WILD
        if (c.value == "Wild") {

            wildColor = chooseColor(p);

            cout << "Color changed to "
                 << wildColor
                 << endl;
        }

        // +4
        else if (c.value == "+4") {

            wildColor = chooseColor(p);

            cout << "Color changed to "
                 << wildColor
                 << endl;

            pendingDraw += 4;

            pendingType = "+4";

            cout << "Next player must draw "
                 << pendingDraw
                 << " cards or stack +4\n";
        }

        // +2
        else if (c.value == "+2") {

            pendingDraw += 2;

            pendingType = "+2";

            cout << "Next player must draw "
                 << pendingDraw
                 << " cards or stack +2\n";
        }

        // SKIP
        else if (c.value == "Skip") {

            skipTurn = true;

            cout << "Next player skipped!\n";
        }

        // REVERSE
        else if (c.value == "Reverse") {

            if (players.size() == 2) {

                skipTurn = true;

                cout << "Reverse acts like Skip!\n";
            }

            else {

                direction *= -1;

                cout << "Direction reversed!\n";
            }
        }
    }
 // =========================
    // GAME LOG
    // =========================

    void showChat() {

        cout << "\n========= GAME LOG =========\n";

        for (string s : chat) {

            cout << s << endl;
        }

        cout << "============================\n";
    }

    // =========================
    // CHECK SPECIAL CARD
    // =========================

    bool hasSpecialCard(Player &p) {

        for (auto c : p.hand) {

            if (c.value == pendingType)
                return true;
        }

        return false;
    }
   // =========================
    // HUMAN STACK
    // =========================

    bool playerStack(Player &p) {

        cout << "\nPenalty +"
             << pendingDraw
             << " active!\n";

        if (!hasSpecialCard(p)) {

            cout << "You don't have "
                 << pendingType
                 << endl;

            return false;
        }

        int ask;

        cout << "You have "
             << pendingType
             << ". Stack it? (1/0): ";

        cin >> ask;

        if (ask == 0)
            return false;

        p.showCards();

        int choice;

        cout << "Choose "
             << pendingType
             << " card index: ";

        cin >> choice;

        choice--;

        if (choice < 0 ||
            choice >= p.hand.size()) {

            cout << "Invalid index\n";

            return false;
        }

        Card c = p.hand[choice];

        if (c.value != pendingType) {

            cout << "Wrong card!\n";

            return false;
        }

        discard.push(c);

        p.hand.erase(
            p.hand.begin() + choice
        );

        cout << p.name
             << " STACKED "
             << c.value
             << endl;

        chat.push_back(
            p.name + " stacked " + c.value
        );

        apply(c, p);

        return true;
    }

    // =========================
    // BOT STACK
    // =========================

    bool botStack(Player &p) {

        for (int i = 0; i < p.hand.size(); i++) {

            if (p.hand[i].value == pendingType) {

                Card c = p.hand[i];

                discard.push(c);

                p.hand.erase(
                    p.hand.begin() + i
                );

                cout << p.name
                     << " STACKED "
                     << c.value
                     << endl;

                chat.push_back(
                    p.name + " stacked " + c.value
                );

                apply(c, p);

                return true;
            }
        }

        return false;
    }
 // =========================
    // HUMAN TURN
    // =========================

    void playerTurn(Player &p) {

        Card top = discard.top();

        cout << "\n============================\n";

        cout << "TURN: "
             << p.name
             << endl;

        cout << "Top Card: "
             << top.color
             << " "
             << top.value
             << endl;

        cout << "Active Color: "
             << wildColor
             << endl;

        cout << "============================\n";

        p.showCards();

        // PENALTY
        if (pendingDraw > 0) {

            bool stacked = playerStack(p);

            if (stacked)
                return;

            cout << p.name
                 << " draws "
                 << pendingDraw
                 << " cards!\n";

            for (int i = 0; i < pendingDraw; i++) {

                Card d = drawCard();

                p.addCard(d);

                cout << "Received "
                     << d.color
                     << " "
                     << d.value
                     << endl;
            }

            pendingDraw = 0;

            pendingType = "";

            return;
        }

        bool drawn = false;

        while (true) {

            int has;

            cout << "Do you have playable card? "
                 << "(1/0): ";

            cin >> has;

            // DRAW
            if (has == 0 && !drawn) {

                Card d = drawCard();

                p.addCard(d);

                drawn = true;

                cout << "Drew "
                     << d.color
                     << " "
                     << d.value
                     << endl;

                chat.push_back(
                    p.name + " drew card"
                );

                p.showCards();
//CHECK DRAWN CARD
                if (valid(d, top)) {

                    int playNow;

                    cout << "Play drawn card? (1/0): ";

                    cin >> playNow;

                    if (playNow == 1) {

                        discard.push(d);

                        p.hand.pop_back();

                        cout << "Played "
                             << d.color
                             << " "
                             << d.value
                             << endl;

                        apply(d, p);

                        return;
                    }
                }

                continue;
            }

            if (has == 0 && drawn)
                return;

            int choice;

            cout << "Choose card: ";

            cin >> choice;

            choice--;

            if (choice < 0 ||
                choice >= p.hand.size()) {

                cout << "Invalid Choice\n";

                continue;
            }

            Card c = p.hand[choice];

            if (!valid(c, top)) {

                cout << "Invalid Move!\n";

                continue;
            }

            discard.push(c);

            p.hand.erase(
                p.hand.begin() + choice
            );

            cout << "Played "
                 << c.color
                 << " "
                 << c.value
                 << endl;

            chat.push_back(
                p.name + " played " +
                c.color + " " +
                c.value
            );

            apply(c, p);

            break;
        }
    }

    // =========================
    // BOT TURN
    // =========================

    void botTurn(Player &p) {

        Card top = discard.top();

        cout << "\n============================\n";

        cout << "BOT TURN: "
             << p.name
             << endl;

        // ONLY CARD COUNT
        cout << p.name
             << " has "
             << p.hand.size()
             << " cards\n";

        cout << "Top Card: "
             << top.color
             << " "
             << top.value
             << endl;

        cout << "Active Color: "
             << wildColor
             << endl;

        cout << "============================\n";
        // PENALTY SYSTEM
        if (pendingDraw > 0) {

            bool stacked = botStack(p);

            if (stacked)
                return;

            cout << p.name
                 << " has no "
                 << pendingType
                 << endl;

            cout << p.name
                 << " draws "
                 << pendingDraw
                 << " cards!\n";

            for (int i = 0; i < pendingDraw; i++) {

                Card d = drawCard();

                p.addCard(d);
            }

            cout << p.name
                 << " now has "
                 << p.hand.size()
                 << " cards\n";

            pendingDraw = 0;

            pendingType = "";

            return;
        }

        // PLAY CARD
        for (int i = 0; i < p.hand.size(); i++) {

            if (valid(p.hand[i], top)) {

                Card c = p.hand[i];

                discard.push(c);

                p.hand.erase(
                    p.hand.begin() + i
                );

                cout << p.name
                     << " played "
                     << c.color
                     << " "
                     << c.value
                     << endl;

                cout << p.name
                     << " now has "
                     << p.hand.size()
                     << " cards\n";

                chat.push_back(
                    p.name + " played " +
                    c.color + " " +
                    c.value
                );

                apply(c, p);

                return;
            }
        }

        // NO CARD -> DRAW
        cout << p.name
             << " has no playable card\n";

        Card d = drawCard();

        p.addCard(d);

        cout << p.name
             << " drew a card\n";

        chat.push_back(
            p.name + " drew card"
        );

        // PLAY DRAWN CARD
        if (valid(d, top)) {

            cout << p.name
                 << " played drawn card "
                 << d.color
                 << " "
                 << d.value
                 << endl;

            discard.push(d);

            p.hand.pop_back();

            apply(d, p);
        }

        cout << p.name
             << " now has "
             << p.hand.size()
             << " cards\n";
    }
    // =========================
    // NEXT TURN
    // =========================

    void nextTurn() {

        if (skipTurn) {

            current = (
                current +
                direction +
                players.size()
            ) % players.size();

            skipTurn = false;
        }

        current = (
            current +
            direction +
            players.size()
        ) % players.size();
    }

    // =========================
    // GAME LOOP
    // =========================

    void playGame() {

        while (true) {

            Player &p = players[current];

            if (p.isBot)
                botTurn(p);

            else
                playerTurn(p);

            if (p.hasWon()) {

                cout << "\n"
                     << p.name
                     << " WINS THE GAME!\n";

                break;
            }

            nextTurn();

            showChat();
        }
    }
};
// =========================
// MAIN
// =========================

int main() {

    cout << "==== UNO FINAL GAME ====\n";

    int mode;

    cout << "1. Human vs Bots\n";
    cout << "2. Human vs Human\n";

    cout << "Enter Mode: ";

    cin >> mode;

    int n;

    cout << "Players (2-4): ";

    cin >> n;

    if (n < 2 || n > 4)
        n = 2;

    vector<Player> players;

    cin.ignore();

    // HUMAN VS BOTS
    if (mode == 1) {

        string name;

        cout << "Enter your name: ";

        getline(cin, name);

        players.push_back(
            Player(name, false)
        );

        for (int i = 1; i < n; i++) {

            players.push_back(
                Player(
                    "Bot_" + to_string(i),
                    true
                )
            );
        }
    }

    // HUMAN VS HUMAN
    else {

        for (int i = 0; i < n; i++) {

            string name;

            cout << "Player "
                 << i + 1
                 << ": ";

            getline(cin, name);

            players.push_back(
                Player(name, false)
            );
        }
    }

    UNOGame game(players);

    game.playGame();

    return 0;
}
