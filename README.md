
#include <iostream>
#include <string>
using namespace std;

class Bus
{
public:
    int busNo;
    string source, destination;
    string departureTime;
    int totalSeats;
    int availableSeats;
    float fare;

    Bus(int no, string src, string dest,
        string time, int seats, float price)
    {
        busNo = no;
        source = src;
        destination = dest;
        departureTime = time;
        totalSeats = seats;
        availableSeats = seats;
        fare = price;
    }

    void displayBus()
    {
        cout << "\nBus Number: " << busNo;
        cout << "\nSource: " << source;
        cout << "\nDestination: " << destination;
        cout << "\nDeparture Time: " << departureTime;
        cout << "\nTotal Seats: " << totalSeats;
        cout << "\nAvailable Seats: " << availableSeats;
        cout << "\nTicket Fare: Rs. " << fare << endl;
    }
};

class Reservation
{
public:
    int ticketID;
    string passengerName;
    int age;
    int busNumber;
    int seatNumber;
    float amount;
    bool booked;

    Reservation()
    {
        booked = false;
    }
};

class BusManagement
{
    Bus buses[3] = {
        Bus(101, "Delhi", "Chandigarh", "08:00 AM", 40, 500),
        Bus(102, "Rohtak", "Delhi", "10:00 AM", 35, 250),
        Bus(103, "Delhi", "Jaipur", "02:00 PM", 40, 600)
    };

    Reservation tickets[100];
    int ticketCount = 0;
    int nextTicketID = 1001;

public:

    void displayRoutes()
    {
        cout << "\n========== AVAILABLE BUS ROUTES ==========\n";

        for(int i = 0; i < 3; i++)
        {
            buses[i].displayBus();
            cout << "----------------------------------\n";
        }
    }

    void checkSeats()
    {
        int no;
        cout << "\nEnter Bus Number: ";
        cin >> no;

        for(int i = 0; i < 3; i++)
        {
            if(buses[i].busNo == no)
            {
                cout << "\nAvailable Seats: "
                     << buses[i].availableSeats << endl;
                return;
            }
        }

        cout << "\nBus not found!";
    }

    void bookTicket()
    {
        if(ticketCount >= 100)
        {
            cout << "\nReservation limit reached!";
            return;
        }

        int no;

        cout << "\nEnter Bus Number: ";
        cin >> no;

        for(int i = 0; i < 3; i++)
        {
            if(buses[i].busNo == no)
            {
                if(buses[i].availableSeats == 0)
                {
                    cout << "\nNo seats available!";
                    return;
                }

                Reservation r;

                cout << "Enter Passenger Name: ";
                cin.ignore();
                getline(cin, r.passengerName);

                cout << "Enter Age: ";
                cin >> r.age;

                if(r.age <= 0)
                {
                    cout << "\nInvalid age!";
                    return;
                }

                r.ticketID = nextTicketID++;
                r.busNumber = no;
                r.seatNumber =
                    buses[i].totalSeats -
                    buses[i].availableSeats + 1;

                r.amount = buses[i].fare;
                r.booked = true;

                buses[i].availableSeats--;

                tickets[ticketCount] = r;
                ticketCount++;

                cout << "\n===== TICKET BOOKED SUCCESSFULLY =====";
                cout << "\nTicket ID: " << r.ticketID;
                cout << "\nPassenger Name: " << r.passengerName;
                cout << "\nAge: " << r.age;
                cout << "\nBus Number: " << r.busNumber;
                cout << "\nSeat Number: " << r.seatNumber;
                cout << "\nAmount: Rs. " << r.amount << endl;

                return;
            }
        }

        cout << "\nInvalid Bus Number!";
    }

    void cancelTicket()
    {
        int id;

        cout << "\nEnter Ticket ID to Cancel: ";
        cin >> id;

        for(int i = 0; i < ticketCount; i++)
        {
            if(tickets[i].ticketID == id &&
               tickets[i].booked == true)
            {
                tickets[i].booked = false;

                for(int j = 0; j < 3; j++)
                {
                    if(buses[j].busNo ==
                       tickets[i].busNumber)
                    {
                        buses[j].availableSeats++;
                        break;
                    }
                }

                cout << "\nTicket Cancelled Successfully!";
                return;
            }
        }

        cout << "\nTicket not found or already cancelled!";
    }

    void searchTicket()
    {
        int id;

        cout << "\nEnter Ticket ID: ";
        cin >> id;

        for(int i = 0; i < ticketCount; i++)
        {
            if(tickets[i].ticketID == id &&
               tickets[i].booked == true)
            {
                cout << "\n===== TICKET DETAILS =====";
                cout << "\nTicket ID: " << tickets[i].ticketID;
                cout << "\nPassenger Name: "
                     << tickets[i].passengerName;
                cout << "\nAge: " << tickets[i].age;
                cout << "\nBus Number: " << tickets[i].busNumber;
                cout << "\nSeat Number: " << tickets[i].seatNumber;
                cout << "\nAmount: Rs. " << tickets[i].amount;
                cout << "\nStatus: Confirmed\n";
                return;
            }
        }

        cout << "\nTicket not found!";
    }

    void displayAllTickets()
    {
        cout << "\n========== ALL RESERVATIONS ==========\n";

        bool found = false;

        for(int i = 0; i < ticketCount; i++)
        {
            if(tickets[i].booked)
            {
                found = true;

                cout << "\nTicket ID: "
                     << tickets[i].ticketID;

                cout << "\nPassenger: "
                     << tickets[i].passengerName;

                cout << "\nBus Number: "
                     << tickets[i].busNumber;

                cout << "\nSeat Number: "
                     << tickets[i].seatNumber;

                cout << "\nFare: Rs. "
                     << tickets[i].amount << endl;

                cout << "-----------------------------";
            }
        }

        if(!found)
        {
            cout << "\nNo active reservations found!";
        }
    }

    void menu()
    {
        int choice;

        do
        {
            cout << "\n\n======================================";
            cout << "\n BUS ROUTE AND TICKET MANAGEMENT SYSTEM";
            cout << "\n======================================";

            cout << "\n1. Display Bus Routes";
            cout << "\n2. Check Available Seats";
            cout << "\n3. Book Ticket";
            cout << "\n4. Cancel Ticket";
            cout << "\n5. Search Ticket";
            cout << "\n6. Display All Reservations";
            cout << "\n7. Exit";

            cout << "\n\nEnter Your Choice: ";
            cin >> choice;

            switch(choice)
            {
                case 1:
                    displayRoutes();
                    break;

                case 2:
                    checkSeats();
                    break;

                case 3:
                    bookTicket();
                    break;

                case 4:
                    cancelTicket();
                    break;

                case 5:
                    searchTicket();
                    break;

                case 6:
                    displayAllTickets();
                    break;

                case 7:
                    cout << "\nThank You for Using the System!";
                    break;

                default:
                    cout << "\nInvalid Choice! Try Again.";
            }

        } while(choice != 7);
    }
};

int main()
{
    BusManagement system;

    system.menu();

    return 0;
}
