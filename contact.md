---
layout: default
title: Contact Us — Book Tech Help in Atlanta
description: "Call or text (678) 561-3435, or send a message to book a home visit or ask a question. We reply within one business day."
---

<h1>Contact Us</h1>
<p>Have a question or want to book? Call or text us, or send a message and we’ll get back within one business day.</p>
<p>Prefer to pick a time now? <a class="btn" href="https://calendar.app.google/mx1MU3xUgnipYE9J8">Book a session</a></p><iframe src="https://calendar.google.com/calendar/appointments/schedules/AcZssZ1kQUh0D9S6svxRWRM20S2Kvh7R0Ra8WJtMRprParZEdF2oPflwJ6X_WBiYpKlYcJDy7o-o8cyZ?gv=true" style="border: 0" width="100%" height="600" frameborder="0"></iframe><p class="caption">Appointments Monday–Friday, 9 AM–5 PM · Saturday mornings by appointment · Closed Sundays</p>

<form id="contactForm" action="https://forms.gle/iNwjL6GxqjUjewus7" method="POST">
  <div class="row">
    <label>Full Name
      <input type="text" name="name" required/>
    </label>
    <label>Email
      <input type="email" name="email" required/>
    </label>
  </div>
  <label>Phone (optional)
    <input type="tel" name="phone"/>
  </label>
  <label>How can we help?
    <textarea name="message" rows="6" required></textarea>
  </label>
  <input type="hidden" name="_subject" value="New inquiry from SunnySide IT Support"/>
  <p><button class="btn" type="submit">Send Message</button></p>
  <p class="caption">Prefer email or phone? <a href="mailto:sunnyside@headlinework.com">sunnyside@headlinework.com</a> · <a href="tel:+16785613435">(678) 561-3435</a></p>
</form>

<script>
document.getElementById('contactForm').addEventListener('submit', function(e){
  // Let the form post to Formspree normally; this is just an accessible confirmation for no‑JS fallback
  setTimeout(function(){
    alert('Thanks! If you don\'t see a confirmation, we\'ll still receive your message.');
  }, 50);
});
</script>
