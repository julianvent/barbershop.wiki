# Notification Service – Architecture & Workflow

The notification service provides a clean, extensible mechanism for sending **appointment-related notifications via the email channel**.
Its design is based on the **Decorator Pattern**, which allows adding new delivery channels (WhatsApp, SMS, Push, etc.) without modifying existing logic.

This page documents the architecture with examples from:

* `email.client.js`
* `notification.service.js`
* Core decorator classes (`notifier.js`, `notifier.decorator.js`)
* Email decorator implementation (`notification.email.decorator.js`)

---

## **Table of Contents**

1. [Introduction](#introduction)
2. [Decorator-Based Architecture](#decorator-based-architecture)
   * [Base Notifier](#1-base-notifier)
   * [Notifier Decorator](#2-notifier-decorator)
   * [Email Notifier Decorator](#3-email-notifier-decorator)
3. [Building the Notification Chain](#building-the-notification-chain)
4. [Workflow](#Workflow)
5. [Extending the System](#extending-the-system)

---

# Introduction

The notification module is engineered using the **Decorator Pattern**, which creates a flexible pipeline where each notifier is responsible for a single communication channel.

This provides:

* Clean separation of concerns
* Easy addition of new channels
* Reusable rendering logic
* A single unified workflow regardless of notification type



# Decorator-Based Architecture

The notification pipeline consists of **three conceptual layers**:

1. **Base Notifier** – does nothing by default
2. **Notifier Decorator** – defines the wrapping mechanism
3. **Concrete Decorators** – implement channels (Email, WhatsApp, SMS)



## **1. Base Notifier**

This is the minimum interface that every notifier must implement.
It defines the `send()` contract and acts as the end of the chain.

```js
export class Notifier {
  async send(notificationDTO) {}
}
```



## **2. Notifier Decorator**

A decorator wraps another notifier and extends its behavior while still delegating downward in the chain.

```js
export class NotifierDecorator extends Notifier {
  constructor(notifier) {
    super();
    this.notifier = notifier;
  }

  async send(notification) {
    if (this.notifier?.send) {
      return this.notifier.send(notification);
    }
  }
}
```

This class is responsible only for **chaining behaviors**, not sending notifications.



## **3. Email Notifier Decorator**

This is the concrete decorator that:

* Selects the correct **HTML template**
* Uses `sendEmail()` to deliver the message
* Passes the notification to the next notifier in the chain

```js
export class EmailNotifierDecorator extends NotifierDecorator {
  async send(notification) {
    if (notification.to.email) {
      const { subject, html } = renderByType({
        type: notification.type,
        to: notification.to,
        payload: notification.payload,
      });

      await sendEmail({
        to: notification.to.email,
        subject,
        html,
      });
    }

    return super.send(notification);
  }
}
```

---

# Building the Notification Chain

Inside `NotificationService`, the system constructs the notification chain by wrapping decorators:

```js
let notifier = new Notifier();
notifier = new EmailNotifierDecorator(notifier);
```

### Resulting chain:

```
NotificationService  
   → EmailNotifierDecorator  
       → Notifier (base)
```

### Adding a WhatsApp decorator (example)

If a new channel needs to be added:

```js
notifier = new WhatsAppNotifierDecorator(notifier);
```

The chain becomes:

```
NotificationService  
   → WhatsAppNotifierDecorator  
       → EmailNotifierDecorator  
           → Notifier (base)
```

No changes to:

* NotificationService
* Email decorator
* Templates
* NotificationDTO

---

# Workflow
1. **Appointment event occurs**
   An event happens in the system: an appointment is created, confirmed, canceled, updated, or a reminder must be sent.

2. **NotificationService builds the DTO**
   The corresponding method in `NotificationService` is called (e.g. `appointmentCreated`, `appointmentConfirmed`, etc.).
   It creates a `NotificationDTO` with:

   * `appointmentId`
   * `to` (email/phone of the customer)
   * `type` (e.g. `appointment.created`, `appointment.canceled`, …)
   * `payload` (customer name, date/time, reason, link, etc.)

3. **DTO is sent into the notifier chain**
   `NotificationService` calls:

   ```js
   await notifierChain.send(notificationDTO);
   ```

   where `notifierChain` is the decorated instance:

   ```js
   let notifier = new Notifier();
   notifier = new EmailNotifierDecorator(notifier);
   ```

4. **EmailNotifierDecorator decides whether to send an email**
   Inside `EmailNotifierDecorator.send()`:

   * It checks if `notification.to.email` exists.
   * If there is no email, it skips sending and delegates to `super.send(notification)`.

5. **Template and content are selected by type**
   If an email must be sent:

   * The decorator calls `renderByType({ type, to, payload })`.
   * `renderByType` uses `NOTIFICATION_RENDERERS` to pick the correct renderer (created, confirmed, canceled, reminder, updated).
   * The renderer returns `{ subject, html }` with a fully formatted email.

6. **Email is sent via email client**
   `EmailNotifierDecorator` calls:

   ```js
   await sendEmail({
     to: notification.to.email,
     subject,
     html,
   });
   ```

   This uses the transporter defined in `email.client.js` (Nodemailer) to send the message.

7. **Chain continues (if there are more decorators)**
   After sending the email, the decorator calls:

   ```js
   return super.send(notification);
   ```

   * If there are more decorators (e.g. WhatsApp, SMS), the notification continues through the chain.
   * If not, it ends at the base `Notifier`, which does nothing and finishes the workflow.

---


