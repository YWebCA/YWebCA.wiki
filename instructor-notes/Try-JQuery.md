# Try JQuery

## Level 5

### Section 6

The sample code given for the JQuery-driven animation is the following:

    $(document).ready( function () {
      $('#vacations').on( 'click', '.vacation', function() {
        $(this).toggleClass('highlighted');
        if ( $(this).hasClass('highlighted') ) {
          $(this).animate({ 'top': '-10px' });
        } else {
          $(this).animate({ 'top': '0px' });
        }
      });
    });

However, you'll notice in the demo that, when a highlighted vacation is clicked, the element jumps up a little bit before going back to its original position. This is because DOM manipulation is not instantaneous and events can happen at any time, so we can't expect our callback functions to execute in the order implied by the code structure, especially when animation (which takes time to execute) is involved.

If you didn't want the jump-up, you might try the following:

    $(document).ready( function () {
      $('#vacations').on( 'click', '.vacation', function() {
        if ( $(this).hasClass('highlighted') ) {
          $(this).animate({ 'top': '0px' });
        } else {
          $(this).animate({ 'top': '-10px' });
        }
        $(this).toggleClass('highlighted');
      });
    });

The difference is subtle, but it keeps our `if` check clear of the toggle occurring at an unexpected moment.

Either way, we recommend that you keep yours CSS in your CSS file. It's lighter weight, faster, and easier to modify.
