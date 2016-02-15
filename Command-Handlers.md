# Example Command Handlers
```C#
    public class CreatePromotionDraftCommand: ICommand
    {
        public string PromotionName { get; set; }
    }

    public class CreatePromotionDraftCommandHandler : ICommandHandler<CreatePromotionDraftCommand>
    {
        private readonly IPromotionRepository _promotionRepository;
        private readonly IUserInRoleRepository _userInRoleRepository;
        private readonly ICurrentUserProvider _currentUserProvider;

        public CreatePromotionCommandHandler(
            IPromotionRepository promotionRepository, 
            IUserInRoleRepository userInRoleRepository,
            ICurrentUserProvider currentUserProvider)
        {
            _promotionRepository = promotionRepository;
            _userInRoleRepository = userInRoleRepository;
            _currentUserProvider = currentUserProvider;
        }

        public void Handle(CreatePromotionDraftCommand command)
        {
            Editor owner = _userInRoleRepository.GetEditor(_currentUserProvider.GetCurrentUserId());
            PromotionDraft draft = new PromotionDraft(command.PromotionName, owner);
            _promotionRepository.Store(draft);
        }
    }
```

```C#
    public class ApproveDraft : ICommand
    {
        public Guid ApprovalProcessId { get; set; }
    }

    public class ApproveDraftCommandHandler : ICommandHandler<ApproveDraft>
    {
        private readonly IApprovalRepository _approvalRepository;
        private readonly IUserInRoleRepository _userInRoleRepository;
        private readonly ICurrentUserProvider _currentUserProvider;

        public CreatePromotionCommandHandler(
            IApprovalRepository approvalRepository,
            IUserInRoleRepository userInRoleRepository,
            ICurrentUserProvider currentUserProvider)
        {
            _approvalRepository = approvalRepository;
            _userInRoleRepository = userInRoleRepository;
            _currentUserProvider = currentUserProvider;
        }

        public void Handle(ApproveDraft command)
        {
            Editor editor = _userInRoleRepository.GetEditor(_currentUserProvider.GetCurrentUserId());
            ApprovalProcess process = approvalRepository.GetApprovalProcess(command.ApprovalProcessId);
            process.ApproveFor(editor);
        }
    }
```
# Adding auditing
```C#
    public class AuditingCommandHandler<T> : ICommandHandler<T> where T : ICommand
    {
        private readonly AuditLogger _logger;
        private readonly ICommandHandler<T> _innerHandler;

        public AuditingCommandHandler(ICommandHandler<T> innerHandler, AuditLogger logger)
        {
            _innerHandler = innerHandler;
            _logger = logger;
        }

        public void Handle(T command)
        {
            string serializedEvent = JsonConvert.SerializeObject(command);
            _innerHandler.Handle(command);
            _logger.LogAction("User performed " + typeof(T).Name + Environment.NewLine + serializedEvent);
        }
    }
```

# Adding Transactions
```C#
    public class TransactionalCommandHandler<T> : ICommandHandler<T> where T : ICommand
    {
        private ICommandHandler<T> _innerHandler;
        private PromotionContext _context;

        public TransactionalCommandHandler(ICommandHandler<T> handler, PromotionContext context)
        {
            _context = context;
            _innerHandler = handler;
        }

        public void Handle(T command)
        {
            _innerHandler.Handle(command);
            _context.SaveChanges();
        }
    }
```