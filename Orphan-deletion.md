```C#
public class CustomerContext : DbContext {
    public DbSet<Customer> Customers { get; set; }
    public DbSet<Address> Addresses { get; set; }
    
public override int SaveChanges() {
        foreach (var orphan in Addresses.Local.Where(a => a.Customer == null)) {
            Addresses.Remove(orphan);
        }
    }
}
```