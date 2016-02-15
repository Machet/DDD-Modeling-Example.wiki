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
public abstract class ValueObject<T> : IEquatable<T>
    where T : ValueObject<T>
{

    public override bool Equals(object obj)
    {
        if (obj == null)
        {
            return false;
        }

        T other = obj as T;
        return Equals(other);
    }

    public override int GetHashCode()
    {
        IEnumerable<FieldInfo> fields = GetFields();
        int startValue = 17;
        int multiplier = 59;
        int hashCode = startValue;

        foreach (FieldInfo field in fields)
        {
            object value = field.GetValue(this);

            if (value != null)
            {
                hashCode = hashCode * multiplier + value.GetHashCode();
            }
        }

        return hashCode;
    }

    public virtual bool Equals(T other)
    {
        if (other == null)
        {
            return false;
        }

        Type t = GetType();
        Type otherType = other.GetType();

        if (t != otherType)
        {
            return false;
        }

        FieldInfo[] fields = t.GetFields(BindingFlags.Instance | BindingFlags.NonPublic | BindingFlags.Public);

        foreach (FieldInfo field in fields)
        {
            object value1 = field.GetValue(other);
            object value2 = field.GetValue(this);

            if (value1 == null)
            {
                if (value2 != null)
                {
                    return false;
                }
            }
            else if (!value1.Equals(value2))
            {
                return false;
            }

        }

        return true;
    }

    private IEnumerable<FieldInfo> GetFields()
    {
        Type t = GetType();
        List<FieldInfo> fields = new List<FieldInfo>();

        while (t != typeof(object))
        {
            fields.AddRange(t.GetFields(BindingFlags.Instance | BindingFlags.NonPublic | BindingFlags.Public));
            t = t.BaseType;
        }

        return fields;

    }

    public static bool operator ==(ValueObject<T> x, ValueObject<T> y)
    {
        return x.Equals(y);
    }

    public static bool operator !=(ValueObject<T> x, ValueObject<T> y)
    {
        return !(x == y);
    }
}

// Usage
public class Address : ValueObject<Address>
{
    ...
}
```
