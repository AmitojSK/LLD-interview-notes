# Congratulation for your new offer

> Automatically generated interview-preparation note.

## Original problem

You've been an amazing part of the LLDcoding community — reading our blogs, practicing problems, and pushing your LLD skills forward.

## Interview-ready answer

## Problem understanding
The problem involves designing a simple email notification system that congratulates users on receiving a new job offer. The system should handle sending personalized emails, potentially managing multiple users and ensuring reliable delivery. Key constraints include handling scalability for many users, supporting personalization, and ensuring fault tolerance.

## Interview answer
To design a congratulatory email notification system, we first identify key components:
1. **User Management**: Stores user details and their email addresses.
2. **Email Template**: Holds the generic congratulation message with placeholders for personalization.
3. **Email Service**: Responsible for composing and sending emails, handling retries and failures.
4. **Notification Trigger**: An event or method triggered when a user receives an offer.

**Design principles**:
- Keep the system modular, separating email composition from sending logic.
- Support asynchronous email sending to improve responsiveness.
- Use a retry mechanism to handle transient failures.
- Ensure personalization without exposing sensitive data.
- Support scalability by queuing email tasks.

**Trade-offs**:
- Synchronous sending blocks application responsiveness; asynchronous adds complexity.
- Storing templates in code vs. DB/external service — DB offers easier updates, code offers faster access.
- Adding an email queue adds overhead but improves reliability and scalability.

## Java implementation
```java
import java.util.concurrent.*;
import java.util.*;

public class User {
    private String name;
    private String email;

    public User(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public String getName() { return name; }
    public String getEmail() { return email; }
}

public interface EmailSender {
    boolean send(String email, String subject, String body);
}

public class SmtpEmailSender implements EmailSender {
    @Override
    public boolean send(String email, String subject, String body) {
        // Implement sending logic via SMTP or 3rd party here.
        // Simulate sending success
        System.out.println("Sending email to " + email + " with subject: " + subject);
        return true;
    }
}

public class EmailNotificationService {
    private final EmailSender emailSender;
    private final ExecutorService executor;
    private static final int MAX_RETRIES = 3;

    public EmailNotificationService(EmailSender emailSender) {
        this.emailSender = emailSender;
        this.executor = Executors.newFixedThreadPool(5);
    }

    public void sendCongratulationEmail(User user) {
        Runnable emailTask = () -> {
            String subject = "Congratulations on your new offer!";
            String body = createEmailBody(user);
            int attempts = 0;
            boolean sent = false;
            while (attempts < MAX_RETRIES && !sent) {
                sent = emailSender.send(user.getEmail(), subject, body);
                attempts++;
                if (!sent) {
                    try {
                        Thread.sleep(1000); // wait before retrying
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                        return;
                    }
                }
            }
            if (!sent) {
                System.err.println("Failed to send email to " + user.getEmail());
            }
        };
        executor.submit(emailTask);
    }

    private String createEmailBody(User user) {
        return String.format(
            "Hi %s,\n\nYou've been an amazing part of our community — reading our blogs, practicing problems, and pushing your LLD skills forward. Congratulations on your new offer!\n\nBest wishes,\nLLDcoding Team",
            user.getName());
    }

    public void shutdown() {
        executor.shutdown();
    }
}
```
**Explanation**:
- `User` class holds the user's data.
- `EmailSender` interface abstracts sending logic, allowing mock or real implementations.
- `SmtpEmailSender` simulates SMTP sending.
- `EmailNotificationService` manages asynchronous sending with retry logic using a thread pool.
- The email body includes personalization.
- `shutdown()` allows graceful termination.

**Failure modes and edge cases**:
- Email sending failure is retried with backoff.
- Interrupted threads stop retries gracefully.
- No blocking on main thread when sending email.
- Missing user data can cause NPE; validation should be added in a complete system.

## Key follow-up questions
1. **Q:** How would you scale this email notification system to handle millions of users?  
   **A:** Use a distributed message queue (e.g., Kafka, RabbitMQ) to queue email tasks. Worker services can consume from the queue asynchronously, horizontally scaling email sending. Store templates in a database or templating service for dynamic content. Use third-party services with high throughput (e.g., SES, SendGrid).

2. **Q:** How can you ensure email delivery and handle bounces?  
   **A:** Integrate with email services that provide delivery status webhooks. Track bounces and failures, marking emails or users accordingly. Implement feedback loops to suspend emails to invalid addresses.

3. **Q:** What security considerations apply to sending personalized emails?  
   **A:** Avoid exposing sensitive user data in email content. Sanitize inputs to prevent injection. Use secure connections (TLS) for sending emails. Protect user privacy by only including necessary info.

4. **Q:** How would you test this email notification component?  
   **A:** Use mocks or stubs for the `EmailSender` to verify email content generation and sending attempts. Write unit tests for retry logic and edge cases like failures and interrupted sends. Employ integration tests with a sandbox SMTP server.

5. **Q:** How would you handle localization and multiple languages in email content?  
   **A:** Use resource bundles or template engines that support localization. Detect user preferred language and dynamically choose the template or content accordingly.

## Takeaways
- Decouple email creation from sending to enhance modularity and testability.
- Asynchronous processing improves performance and scalability.
- Retry mechanisms help handle transient failures.
- Personalization improves user experience but requires privacy safeguards.
- Scalable email systems often require queuing and integration with third-party email platforms.
- Testing email logic needs mocking external dependencies for reliability.
