# SISB.DataAccess

CRM-style persistence project. Keep repository contracts in Interface/ and implementations in Implementation/. ApplicationDbContext, EF configurations and migrations belong here. Stock workflows must be committed through a transaction/unit-of-work boundary; do not save each row independently in multi-step operations.
