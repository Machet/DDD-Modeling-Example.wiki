# Using Layer Supertype + Unit of Work
```C#
public abstract class Entity 
{
    public int Id { get; protected set; }
    public int Version { get; protected set; }
    public ICollection<IDomainEvent> Events { get; protected set; }

    public Entity 
    {
        Events = new List<IDomainEvent>();
    }
}

// usage
public Payment RecordPayment(decimal paymentAmount, IBalanceCalculator balanceCalculator)
{
    var payment = new Payment(paymentAmount, this);

    _payments.Add(payment);

    Balance = balanceCalculator.Calculate(this);

    if (Balance == 0)
        Events.Add(new FeePaidOff(this));

    return payment;
}

// sending
public override int SaveChanges() 
{
    var domainEventEntities = ChangeTracker.Entries<IEntity>()
        .Select(po => po.Entity)
        .Where(po => po.Events.Any())
        .ToArray();

    foreach (var entity in domainEventEntities)
    {
        var events = entity.Events.ToArray();
        entity.Events.Clear();
        foreach (var domainEvent in events)
        {
            _dispatcher.Dispatch(domainEvent);
        }
    }

    return base.SaveChanges();
}
```

# Using event bus
```C#
    public abstract class DomainEventBus
    {
        private static DomainEventBus _current;

        public static DomainEventBus Current
        {
            get
            {
                if (_current == null)
                {
                    _current = new DefaultDomainEventBus();
                }

                return _current;
            }

            set
            {
                if (value == null)
                {
                    throw new ArgumentNullException("DomainEventBus");
                }

                _current = value;
            }
        }

        public void Raise<T>(T @event) where T : IDomainEvent
        {
            IEnumerable<IDomainEventHandler<T>> handlers = GetEventHandlers<T>();
            foreach (var handler in handlers)
            {
                handler.Handle(@event);
            }
        }

        protected abstract IEnumerable<IDomainEventHandler<T>> GetEventHandlers<T>() where T : IDomainEvent;
    }

    public class DefaultDomainEventBus : DomainEventBus
    {
        protected override IEnumerable<IDomainEventHandler<T>> GetEventHandlers<T>()
        {
            return new List<IDomainEventHandler<T>>();
        }
    }

// in composition root
// using container
DomainEventBus.Current = new SimpleInjectorEventBus(container);

public class SimpleInjectorEventBus : DomainEventBus
{
    private readonly Container _container;

    public SimpleInjectorEventBus(Container container)
    {
        _container = container;
    }

    protected override IEnumerable<IDomainEventHandler<T>> GetEventHandlers<T>()
    {
        return _container.GetAllInstances<IDomainEventHandler<T>>();
    }
}

// using pure DI
public class PureDomainEventBus : DomainEventBus
{
    protected override IEnumerable<IDomainEventHandler<T>> GetEventHandlers<T>()
    {
        var perRequestStore = PerRequestStore.Current;
        yield return new AuditOccurrenceEventHandler<T>(perRequestStore.AuditLogger.Value);

        if (typeof(T) == typeof(SeatAssignedToUser))
        {
            var handler = (IDomainEventHandler<T>)perRequestStore.SendNotificationHandler.Value;
            yield return new AuditingEventHandler<T>(handler, perRequestStore.AuditLogger.Value);
        }

        if (typeof(T) == typeof(FreeTicketGranted))
        {
            var handler = (IDomainEventHandler<T>)perRequestStore.SendNotificationHandler.Value;
            yield return new AuditingEventHandler<T>(handler, perRequestStore.AuditLogger.Value);
        }

        yield break;
    }
}
```
