# JavaScript Roadtrip Part 2

## Level 2

### Section 6

A better solution:

    var dayOfWeek = "Friday";
    for (trainNumber = 1; trainNumber <= totalTrains; trainNumber++) {
      if (trainNumber == 3) {
        if (dayOfWeek == "Sunday") {
          console.log("Train #3 is running.");
        } else {
          console.log("Train #3 is not operational.");
        }
      } else {
        if (trainNumber <= operationalTrains) {
          console.log("Train #" + trainNumber + " is running.");
        } else if (trainNumber == 10 || trainNumber == 12 ) {
          console.log("Train # " + trainNumber + " will begin running at noon.");
        } else {
          console.log("Train #" + trainNumber + " is not operational.");
        }
      }
    }
