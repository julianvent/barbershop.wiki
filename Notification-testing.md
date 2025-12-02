# Email Notification Workflow Tests

File: `backend/tests/services/email.client.test.js`  

This page documents the automated tests for the **email notification module**, which is responsible for sending transactional emails (such as appointment confirmations, reminders, or status updates) to clients.

The tests validate the behavior of the email integration layer by mocking Nodemailer and injecting a fake transporter via `setEmailTransport()`. This ensures the workflow is fully testable without interacting with real SMTP servers.

## Table of Contents

- [Email Notification Workflow Tests](#email-notification-workflow-tests)
  - [Nodemailer Mock Setup](#nodemailer-mock-setup)
  - [Email & Test Lifecycle](#email--test-lifecycle)
  - [Covered Scenarios](#covered-scenarios)
    - [1. Send a basic email](#1-send-a-basic-email)
    - [2. Support for HTML email templates](#2-support-for-html-email-templates)
    - [3. Log a preview URL in development mode](#3-log-a-preview-url-in-development-mode)


---
## Nodemailer Mock Setup

At the top of the test file, Nodemailer is replaced with a controlled mock:

```js
vi.mock("nodemailer", () => ({
  default: {
    createTransport: vi.fn().mockReturnValue({
      sendMail: vi.fn().mockResolvedValue({ messageId: "test-id" }),
    }),
    createTestAccount: vi.fn().mockResolvedValue({
      user: "test-user",
      pass: "test-pass",
      smtp: { host: "smtp.ethereal.email", port: 587, secure: false },
    }),
    getTestMessageUrl: vi.fn(),
  },
}));
```

## Email & test lifecycle
```js
beforeEach(() => {
  vi.clearAllMocks();

  sendMailMock = vi.fn().mockResolvedValue({ messageId: "mock-id" });
  const mockTransporter = { sendMail: sendMailMock };

  setEmailTransport(mockTransporter);
});
```
---
```
This pattern guarantees:
* A fresh mock for every test
* No shared state between test runs
* The entire email workflow uses the injected transporter only
```

## Covered Scenarios

### 1. Send a basic email

This verifies that:

- `sendEmail()` calls the transporter  
- The payload is forwarded correctly  
- A message ID is returned  

```js
const mailOptions = {
  to: "zs22017021@estudiantes.uv.mx",
  subject: "Test Subject",
  text: "Test Body",
};

const result = await sendEmail(mailOptions);

expect(sendMailMock).toHaveBeenCalledTimes(1);
expect(sendMailMock).toHaveBeenCalledWith(
  expect.objectContaining({
    to: "zs22017021@estudiantes.uv.mx",
    subject: "Test Subject",
    text: "Test Body",
  })
);

expect(result).toEqual({ messageId: "mock-id" });
```

### 2. Support for HTML email templates
This scenario ensures that email templates using HTML bodies (appointment templates, reminders, etc.) work correctly.
```js
it("should support HTML content", async () => {
    const mailOptions = {
      to: "zs22017021@estudiantes.uv.mx",
      subject: "HTML Test",
      html: "<p>HTML Body</p>",
    };

    await sendEmail(mailOptions);

    expect(sendMailMock).toHaveBeenCalledWith(expect.objectContaining({
      html: "<p>HTML Body</p>",
    }));
  });
```
### 3. Log a preview URL in development mode

When running in **development** (or test) environments with Ethereal, Nodemailer can generate a **preview URL** for the email.  
This scenario verifies that the client logs that URL, which is useful for debugging templates without sending real emails.

```js
const originalEnv = process.env.NODE_ENV;
process.env.NODE_ENV = "development";

const consoleSpy = vi.spyOn(console, "log");
nodemailer.getTestMessageUrl.mockReturnValue("http://preview.url");

await sendEmail({ to: "test@example.com", subject: "Dev Test" });

expect(consoleSpy).toHaveBeenCalledWith(
  expect.stringContaining("Preview URL:"),
  "http://preview.url"
);

process.env.NODE_ENV = originalEnv;
```
> Key Features
> * Ensures correct env-based behavior
> * Confirms compatibility with Ethereal debugging
> * Asserts developer-friendly logging
