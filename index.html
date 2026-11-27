import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.time.temporal.ChronoUnit;
import java.util.ArrayList;
import java.util.List;
import java.util.Random;
import java.util.Scanner;

/**
 * HotelRoomBookingSystem.java
 *
 * A complete, self-contained Java program for Grand Stay Hotel Room Booking System.
 * Features:
 * 1. Display Available Rooms (27 rooms priced between ₹1,000 and ₹3,900/night)
 * 2. Book a Room (with date validation, guest details, and live inventory decrement)
 * 3. View Booked Rooms
 * 4. Calculate Room Charges (Base Room Charges + 12% GST)
 * 5. Cancel Reservation & View History of Cancelled Reservations
 */
public class HotelRoomBookingSystem {

    // Data structures to store rooms, active bookings, and cancelled history
    private static final List<Room> rooms = new ArrayList<>();
    private static final List<Reservation> activeBookings = new ArrayList<>();
    private static final List<CancelledReservation> cancelledHistory = new ArrayList<>();
    private static final Scanner scanner = new Scanner(System.in);

    /**
     * Represents a Room Category in Grand Stay Hotel
     */
    static class Room {
        int roomNumber;
        String id;
        String name;
        String category;
        int ratePerNight;
        int maxGuests;
        int totalUnits;
        int availableUnits;

        Room(int roomNumber, String id, String name, String category, int ratePerNight, int maxGuests, int totalUnits) {
            this.roomNumber = roomNumber;
            this.id = id;
            this.name = name;
            this.category = category;
            this.ratePerNight = ratePerNight;
            this.maxGuests = maxGuests;
            this.totalUnits = totalUnits;
            this.availableUnits = totalUnits;
        }
    }

    /**
     * Represents an Active Room Reservation
     */
    static class Reservation {
        String bookingId;
        Room room;
        String guestName;
        String guestEmail;
        int guests;
        LocalDate checkIn;
        LocalDate checkOut;
        long nights;
        long baseCharge;
        long gstAmount;
        long totalCharge;

        Reservation(String bookingId, Room room, String guestName, String guestEmail,
                    int guests, LocalDate checkIn, LocalDate checkOut, long nights,
                    long baseCharge, long gstAmount, long totalCharge) {
            this.bookingId = bookingId;
            this.room = room;
            this.guestName = guestName;
            this.guestEmail = guestEmail;
            this.guests = guests;
            this.checkIn = checkIn;
            this.checkOut = checkOut;
            this.nights = nights;
            this.baseCharge = baseCharge;
            this.gstAmount = gstAmount;
            this.totalCharge = totalCharge;
        }
    }

    /**
     * Represents a Cancelled Reservation Record
     */
    static class CancelledReservation {
        Reservation reservation;
        String cancelledTimestamp;

        CancelledReservation(Reservation reservation, String cancelledTimestamp) {
            this.reservation = reservation;
            this.cancelledTimestamp = cancelledTimestamp;
        }
    }

    public static void main(String[] args) {
        initializeRooms();
        boolean running = true;

        System.out.println("=====================================================================");
        System.out.println("               WELCOME TO GRAND STAY HOTEL                           ");
        System.out.println("                 Room Booking System (Java)                          ");
        System.out.println("=====================================================================");

        while (running) {
            printMainMenu();
            System.out.print("Enter your choice (1-6): ");
            String choice = scanner.nextLine().trim();

            switch (choice) {
                case "1":
                    displayAvailableRooms();
                    break;
                case "2":
                    bookRoom();
                    break;
                case "3":
                    displayBookedRooms();
                    break;
                case "4":
                    calculateRoomChargesMenu();
                    break;
                case "5":
                    cancelReservationAndHistory();
                    break;
                case "6":
                    running = false;
                    System.out.println("\nThank you for using Grand Stay Hotel Booking System. Goodbye!");
                    break;
                default:
                    System.out.println("\n[Invalid Option] Please enter a number between 1 and 6.");
            }
        }
        scanner.close();
    }

    /**
     * Displays the primary navigation menu
     */
    private static void printMainMenu() {
        int totalAvail = rooms.stream().mapToInt(r -> r.availableUnits).sum();
        int totalUnits = rooms.stream().mapToInt(r -> r.totalUnits).sum();

        System.out.println("\n---------------------------------------------------------------------");
        System.out.printf(" MAIN MENU  |  Available Rooms: %d/%d  |  Active Bookings: %d%n",
                totalAvail, totalUnits, activeBookings.size());
        System.out.println("---------------------------------------------------------------------");
        System.out.println(" 1. Display Available Rooms");
        System.out.println(" 2. Book a Room");
        System.out.println(" 3. View Booked Rooms");
        System.out.println(" 4. Calculate Room Charges");
        System.out.println(" 5. Cancel Reservation & View Cancellation History");
        System.out.println(" 6. Exit");
        System.out.println("---------------------------------------------------------------------");
    }

    /**
     * Feature 1: Display all 27 available rooms with prices and live unit counts
     */
    private static void displayAvailableRooms() {
        int totalAvail = rooms.stream().mapToInt(r -> r.availableUnits).sum();
        int totalUnits = rooms.stream().mapToInt(r -> r.totalUnits).sum();
        long openTypes = rooms.stream().filter(r -> r.availableUnits > 0).count();

        System.out.println("\n=======================================================================================");
        System.out.printf(" AVAILABLE ROOMS & SUITES (%d of %d Rooms Available | %d of %d Room Types Open)%n",
                totalAvail, totalUnits, openTypes, rooms.size());
        System.out.println("=======================================================================================");
        System.out.printf(" %-4s | %-34s | %-10s | %-10s | %-14s%n",
                "No.", "Room Name", "Category", "Rate/Night", "Availability");
        System.out.println("---------------------------------------------------------------------------------------");

        for (Room r : rooms) {
            String status = r.availableUnits > 0
                    ? "Available (" + r.availableUnits + ")"
                    : "Booked Out";
            System.out.printf(" %-4d | %-34s | %-10s | ₹%-9d | %-14s%n",
                    r.roomNumber, r.name, r.category, r.ratePerNight, status);
        }
        System.out.println("=======================================================================================");
    }

    /**
     * Feature 2: Book a room with date selection, charge breakdown, and inventory update
     */
    private static void bookRoom() {
        displayAvailableRooms();
        System.out.print("\nEnter Room No. to book (1-" + rooms.size() + ") or 0 to cancel: ");
        int roomNo = readIntSafe();
        if (roomNo == 0) return;

        Room selectedRoom = findRoomByNumber(roomNo);
        if (selectedRoom == null) {
            System.out.println("[Error] Invalid Room Number.");
            return;
        }
        if (selectedRoom.availableUnits <= 0) {
            System.out.println("[Unavailable] Sorry, '" + selectedRoom.name + "' is currently booked out.");
            return;
        }

        System.out.println("\nSelected: " + selectedRoom.name + " (₹" + selectedRoom.ratePerNight + " / night + 12% GST)");

        System.out.print("Enter Guest Full Name: ");
        String guestName = scanner.nextLine().trim();
        if (guestName.isEmpty()) {
            System.out.println("[Error] Guest name cannot be empty.");
            return;
        }

        System.out.print("Enter Guest Email: ");
        String guestEmail = scanner.nextLine().trim();
        if (guestEmail.isEmpty()) {
            guestEmail = "guest@grandstay.com";
        }

        System.out.print("Enter Number of Guests (Max " + selectedRoom.maxGuests + "): ");
        int guests = readIntSafe();
        if (guests < 1 || guests > selectedRoom.maxGuests) {
            System.out.println("[Error] Guests must be between 1 and " + selectedRoom.maxGuests + ".");
            return;
        }

        LocalDate checkIn = readDate("Enter Check-In Date (YYYY-MM-DD): ");
        if (checkIn == null) return;

        LocalDate checkOut = readDate("Enter Check-Out Date (YYYY-MM-DD): ");
        if (checkOut == null) return;

        long nights = ChronoUnit.DAYS.between(checkIn, checkOut);
        if (nights <= 0) {
            System.out.println("[Error] Check-out date must be at least 1 night after check-in date.");
            return;
        }

        // Calculate charges
        long baseCharge = (long) selectedRoom.ratePerNight * nights;
        long gstAmount = Math.round(baseCharge * 0.12);
        long totalCharge = baseCharge + gstAmount;

        System.out.println("\n--- Room Charges Summary ---");
        System.out.printf("Base Charge (₹%d × %d nights) : ₹%d%n", selectedRoom.ratePerNight, nights, baseCharge);
        System.out.printf("GST (12%%)                     : ₹%d%n", gstAmount);
        System.out.printf("Total Room Charges            : ₹%d%n", totalCharge);
        System.out.print("Confirm booking? (Y/N): ");
        String confirm = scanner.nextLine().trim();

        if (!confirm.equalsIgnoreCase("Y")) {
            System.out.println("Booking aborted.");
            return;
        }

        // Decrement available room count and create reservation
        selectedRoom.availableUnits -= 1;
        String bookingId = "GSH-" + (1000 + new Random().nextInt(9000));
        Reservation res = new Reservation(
                bookingId, selectedRoom, guestName, guestEmail,
                guests, checkIn, checkOut, nights, baseCharge, gstAmount, totalCharge
        );
        activeBookings.add(0, res);

        System.out.println("\n[SUCCESS] Room Booked! Reservation ID: " + bookingId);
    }

    /**
     * Feature 3: View all currently booked rooms
     */
    private static void displayBookedRooms() {
        System.out.println("\n=======================================================================================");
        System.out.printf(" BOOKED ROOMS (%d Active Reservations)%n", activeBookings.size());
        System.out.println("=======================================================================================");

        if (activeBookings.isEmpty()) {
            System.out.println(" No rooms are currently booked.");
            System.out.println("=======================================================================================");
            return;
        }

        long totalRevenue = 0;
        for (Reservation b : activeBookings) {
            totalRevenue += b.totalCharge;
            System.out.printf(" Booking ID : %s | Room: %s%n", b.bookingId, b.room.name);
            System.out.printf(" Guest      : %s (%d Guests) | Email: %s%n", b.guestName, b.guests, b.guestEmail);
            System.out.printf(" Stay Dates : %s to %s (%d Nights)%n", b.checkIn, b.checkOut, b.nights);
            System.out.printf(" Charges    : Base ₹%d + GST ₹%d = Total ₹%d%n",
                    b.baseCharge, b.gstAmount, b.totalCharge);
            System.out.println("---------------------------------------------------------------------------------------");
        }
        System.out.printf(" Total Booked Charges: ₹%d%n", totalRevenue);
        System.out.println("=======================================================================================");
    }

    /**
     * Feature 4: Standalone Room Charges Calculator
     */
    private static void calculateRoomChargesMenu() {
        displayAvailableRooms();
        System.out.print("\nEnter Room No. to calculate charges (1-" + rooms.size() + "): ");
        int roomNo = readIntSafe();
        Room room = findRoomByNumber(roomNo);
        if (room == null) {
            System.out.println("[Error] Invalid Room Number.");
            return;
        }

        System.out.print("Enter Number of Nights: ");
        int nights = readIntSafe();
        if (nights <= 0) {
            System.out.println("[Error] Number of nights must be at least 1.");
            return;
        }

        System.out.print("Enter Number of Rooms: ");
        int units = readIntSafe();
        if (units <= 0) {
            System.out.println("[Error] Number of rooms must be at least 1.");
            return;
        }

        long baseAmount = (long) room.ratePerNight * nights * units;
        long gstAmount = Math.round(baseAmount * 0.12);
        long grandTotal = baseAmount + gstAmount;

        System.out.println("\n=======================================================");
        System.out.println("            ROOM CHARGES ESTIMATE                      ");
        System.out.println("=======================================================");
        System.out.println(" Room Type       : " + room.name);
        System.out.println(" Nightly Rate    : ₹" + room.ratePerNight);
        System.out.println(" Duration        : " + nights + " Night(s) × " + units + " Room(s)");
        System.out.println("-------------------------------------------------------");
        System.out.println(" Base Room Charge: ₹" + baseAmount);
        System.out.println(" GST (12%)       : ₹" + gstAmount);
        System.out.println(" Estimated Total : ₹" + grandTotal);
        System.out.println("=======================================================");
    }

    /**
     * Feature 5: Cancel Reservation & Display Cancelled Reservation History
     */
    private static void cancelReservationAndHistory() {
        System.out.println("\n--- Cancel Reservation & History ---");
        System.out.println(" 1. Cancel an Active Reservation");
        System.out.println(" 2. View History of Cancelled Reservations");
        System.out.print("Enter choice (1-2): ");
        String subChoice = scanner.nextLine().trim();

        if ("1".equals(subChoice)) {
            if (activeBookings.isEmpty()) {
                System.out.println("\nNo active reservations found to cancel.");
                return;
            }
            displayBookedRooms();
            System.out.print("Enter Booking ID to cancel (e.g., GSH-1234): ");
            String id = scanner.nextLine().trim();

            Reservation target = null;
            for (Reservation b : activeBookings) {
                if (b.bookingId.equalsIgnoreCase(id)) {
                    target = b;
                    break;
                }
            }

            if (target == null) {
                System.out.println("[Error] Booking ID '" + id + "' not found.");
                return;
            }

            activeBookings.remove(target);
            if (target.room.availableUnits < target.room.totalUnits) {
                target.room.availableUnits += 1;
            }

            String timestamp = LocalDateTime.now().format(DateTimeFormatter.ofPattern("dd MMM yyyy, hh:mm a"));
            cancelledHistory.add(0, new CancelledReservation(target, timestamp));

            System.out.println("\n[CANCELLED] Reservation " + target.bookingId + " has been cancelled.");
            System.out.println("Room '" + target.room.name + "' is now available again. Refunded: ₹" + target.totalCharge);

        } else if ("2".equals(subChoice)) {
            System.out.println("\n=======================================================================================");
            System.out.printf(" HISTORY OF CANCELLED RESERVATIONS (%d Cancelled)%n", cancelledHistory.size());
            System.out.println("=======================================================================================");
            if (cancelledHistory.isEmpty()) {
                System.out.println(" No cancelled reservations in history yet.");
            } else {
                for (CancelledReservation c : cancelledHistory) {
                    Reservation r = c.reservation;
                    System.out.printf(" %s | %s | Guest: %s | Stay: %s to %s | Refunded: ₹%d | Cancelled: %s%n",
                            r.bookingId, r.room.name, r.guestName, r.checkIn, r.checkOut, r.totalCharge, c.cancelledTimestamp);
                }
            }
            System.out.println("=======================================================================================");
        } else {
            System.out.println("[Invalid Option]");
        }
    }

    // =========================================================================
    // HELPER METHODS & ROOM INITIALIZATION
    // =========================================================================

    private static Room findRoomByNumber(int roomNo) {
        for (Room r : rooms) {
            if (r.roomNumber == roomNo) return r;
        }
        return null;
    }

    private static int readIntSafe() {
        try {
            return Integer.parseInt(scanner.nextLine().trim());
        } catch (NumberFormatException e) {
            return -1;
        }
    }

    private static LocalDate readDate(String prompt) {
        System.out.print(prompt);
        String input = scanner.nextLine().trim();
        try {
            return LocalDate.parse(input);
        } catch (DateTimeParseException e) {
            System.out.println("[Error] Invalid date format. Please use YYYY-MM-DD (e.g., 2026-12-05).");
            return null;
        }
    }

    /**
     * Initializes all 27 rooms priced between ₹1,000 and ₹3,900 per night
     */
    private static void initializeRooms() {
        rooms.clear();
        rooms.add(new Room(1, "std-courtyard", "Standard Cozy Courtyard Room", "Standard", 1200, 2, 4));
        rooms.add(new Room(2, "dlx-ocean", "Deluxe Ocean Horizon Room", "Deluxe", 2100, 3, 3));
        rooms.add(new Room(3, "exec-suite", "Executive Business Suite", "Suite", 3000, 4, 2));
        rooms.add(new Room(4, "pres-penthouse", "Presidential Penthouse Suite", "Suite", 3900, 4, 1));
        rooms.add(new Room(5, "std-garden-twin", "Standard Garden Twin Room", "Standard", 1100, 2, 5));
        rooms.add(new Room(6, "std-classic-single", "Classic Solo Traveler Room", "Standard", 1000, 1, 6));
        rooms.add(new Room(7, "std-city-queen", "Standard City View Queen Room", "Standard", 1350, 2, 4));
        rooms.add(new Room(8, "std-pool-patio", "Standard Poolside Patio Room", "Standard", 1450, 2, 3));
        rooms.add(new Room(9, "std-heritage-king", "Standard Heritage Wing King", "Standard", 1500, 2, 4));
        rooms.add(new Room(10, "dlx-sunset-balcony", "Deluxe Sunset Balcony Room", "Deluxe", 1850, 2, 4));
        rooms.add(new Room(11, "dlx-lagoon-terrace", "Deluxe Lagoon Terrace Room", "Deluxe", 2250, 3, 3));
        rooms.add(new Room(12, "dlx-corner-panoramic", "Deluxe Corner Panoramic Room", "Deluxe", 2400, 3, 3));
        rooms.add(new Room(13, "dlx-family-double", "Deluxe Family Double Queen", "Deluxe", 2550, 4, 4));
        rooms.add(new Room(14, "dlx-executive-king", "Deluxe Executive Club King", "Deluxe", 2650, 2, 3));
        rooms.add(new Room(15, "dlx-botanical-veranda", "Deluxe Botanical Veranda Room", "Deluxe", 1950, 2, 3));
        rooms.add(new Room(16, "dlx-wellness-spa", "Deluxe Wellness & Spa Room", "Deluxe", 2750, 2, 2));
        rooms.add(new Room(17, "suite-junior-atrium", "Junior Atrium Lounge Suite", "Suite", 2850, 3, 3));
        rooms.add(new Room(18, "suite-harbor-view", "Harbor View Terrace Suite", "Suite", 3150, 3, 2));
        rooms.add(new Room(19, "suite-royal-heritage", "Royal Heritage Canopy Suite", "Suite", 3300, 4, 2));
        rooms.add(new Room(20, "suite-skyline-duplex", "Skyline Loft Duplex Suite", "Suite", 3450, 4, 2));
        rooms.add(new Room(21, "suite-grand-ambassador", "Grand Ambassador Corner Suite", "Suite", 3600, 4, 2));
        rooms.add(new Room(22, "suite-imperial-garden", "Imperial Private Villa Suite", "Suite", 3750, 4, 1));
        rooms.add(new Room(23, "std-breeze-balcony", "Standard Breeze Balcony Twin", "Standard", 1250, 2, 4));
        rooms.add(new Room(24, "std-cozy-studio", "Standard Cozy Studio King", "Standard", 1400, 2, 4));
        rooms.add(new Room(25, "dlx-silver-crest", "Deluxe Silver Crest King Room", "Deluxe", 2050, 2, 3));
        rooms.add(new Room(26, "dlx-emerald-bay", "Deluxe Emerald Bay Suite Room", "Deluxe", 2450, 3, 3));
        rooms.add(new Room(27, "suite-regency-crown", "Regency Crown Executive Suite", "Suite", 3850, 4, 1));
    }
}
