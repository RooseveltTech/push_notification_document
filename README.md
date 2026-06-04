# Technical Specification for Notification System (Python/Django)

## Description
This Django and Python version of the Push Notification System maintains high reliability (idempotency, retries, reconciliation, circuit breakers) while leveraging the rich Django ecosystem for faster development and easier maintenance supporting Push, SMS, and Email for 1M+ active users.

#### Core Specification
- [x] At least once delivery with one with exactly once semantics (no duplicates).
- [x] No missed notifications (durable tracking + retries + reconciliation).
- [x] Graceful degradation when any provider fails.
- [x] Full auditability and user preference control.

## REQUIREMENTS
- [x] PostgreSQL for Database
- [x] Redis for caching
- [x] Celery as a broker
- [x] Celery Beat for monitoring
- [x] Python(3.x) + Django

## Database Schema
```
NOTIFICATION_STATUS = [
    ('QUEUED', 'Queued'),
    ('SENT', 'Sent'),
    ('FAILED', 'Failed'),
    ('DELIVERED', 'Delivered'),
    ('READ', 'Read'),
]

NOTIFICATION_PRIORITY = [
  ('NORMAL', 'Normal'),
    ('HIGH', 'High'),
    ('URGENT', 'Urgent'),
]

NOTIFICATION_CHANNELS = [
    ('PUSH', 'Push'),
    ('SMS', 'SMS'),
    ('EMAIL', 'Email'),
]

class PushNotification(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    unique_id = models.UUIDField(unique=True, default=uuid.uuid4, editable=False)
    user = models.ForeignKey("core.User", on_delete=models.CASCADE)
    channel = models.CharField(max_length=20, default='PUSH', choices=NOTIFICATION_CHANNELS)
    priority = models.CharField(max_length=20, default='NORMAL', choices=NOTIFICATION_PRIORITY)
    status = models.CharField(max_length=20, default='QUEUED', choices=NOTIFICATION_STATUS)
    notification_status = models.CharField(max_length=50)
    payload = models.JSONField()
    response = models.JSONField(null=True)
    retries = models.IntegerField()
    scheduled_at = models.DateTimeField(null=True)
    date_created = models.DateTimeField(auto_now_add=True)
    date_updated = models.DateTimeField(auto_now=True)
    class Meta:
        indexes = [
            models.Index(fields=['unique_id']),
            models.Index(fields=['user', 'status', 'date_created']),
        ]
        verbose_name = "PUSH NOTIFICATION"
        verbose_name_plural = "PUSH NOTIFICATIONS"
    @classmethod
    def fetch_notification(cls, unique_id):
        return cls.objects.filter(unique_id=unique_id).first()
    
    @classmethod
    @transaction.atomic
    def create_notification(cls, user, channel, priority, notification_status, payload):
        notification_instance = cls.objects.create(
            user=user,
            channel=channel,
            priority=priority,
            notification_status=notification_status,
            payload=payload,
        )
        transaction.on_commit(lambda unique_id=notification_instance.unique_id: send_notification.delay(
            notification_id=unique_id
        ))
```
### On requests (task.py)
```
    @shared_task(bind=True, max_retries=5, default_retry_delay=10)
    def send_notification(self, notification_id):
```
### DEPENDENCY FOR USAGE
- [x] Track failures per provider in Redis.
- [x] Open circuit -> automatically switch to fallback provider.
- [x] On Fallback Push -> SMS -> Email.
- [x] On reconcilation, celery Beat scheduled task (every 15 mins) that queries pending notifications and calls provider.
- [x] Usage of Multiple workers; example "celery -A cowrywise worker -c 20".
- [x] Connection pooling with psycopg + PgBouncer for Database.
- [x] Use Cluster mode for high throughput.
- [x] Error tracking and performance monitoring eg Sentry, Logger.
- [x] Send critical alerts if Delivery success rate drops below 97%.
- [x] Celery queue lag is greater than 5 minutes.
- [x] Usage of Webhooks and appropriate encrytions of data.
      
