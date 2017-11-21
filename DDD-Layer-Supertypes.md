# Entity
```C#
public abstract class Entity 
{
    public virtual int Id { get; protected set; }
    public virtual int Version { get; protected set; }

    private bool IsNew 
    {
        get { return Id == 0; }
    }

    public override bool Equals(object other) 
    {
        return Equals(other as EntityBase);
    }

    public override int GetHashCode() 
    {
        if (IsNew) 
        {
            return base.GetHashCode();
        }

        return Id;
    }

    public bool Equals(Entity other) 
    {
        if (other == null) 
        {
            return false;
        }

        if (IsNew) 
        {
            return ReferenceEquals(this, other);
        }

        return other.Id == Id && other.GetType() == GetType();
    }
}
```
# Value Object
```C#
public abstract class ValueObject<T> where T : ValueObject<T>
{
    protected abstract IEnumerable<object> GetEqualityComponents();

    public override bool Equals(object obj)
    {
        var valueObject = obj as ValueObject<T>;

        if (ReferenceEquals(valueObject, null)) return false;
        if (GetType() != obj.GetType()) return false;

        return GetEqualityComponents().SequenceEqual(valueObject.GetEqualityComponents());
    }

    public override int GetHashCode()
    {
        return GetEqualityComponents()
            .Aggregate(1, (current, obj) =>
            {
                unchecked
                {
                    return current * 23 + (obj?.GetHashCode() ?? 0);
                }
            });
    }

    public static bool operator ==(ValueObject<T> a, ValueObject<T> b)
    {
        if (ReferenceEquals(a, null) && ReferenceEquals(b, null)) return true;
        if (ReferenceEquals(a, null) || ReferenceEquals(b, null)) return false;
        return a.Equals(b);
    }

    public static bool operator !=(ValueObject<T> a, ValueObject<T> b)
    {
        return !(a == b);
    }
}

// Usage
public class Address : ValueObject<Address>
{
    public string City { get; private set; }
    public string PostalCode { get; private set; }
    public string Street { get; private set; }
    public string Number { get; private set; }

    protected override IEnumerable<object> GetEqualityComponents()
    {
        yield return City;
        yield return PostalCode;
        yield return Street;
        yield return Number;
    }
}
```
