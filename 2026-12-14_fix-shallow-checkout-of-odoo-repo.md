---
commit_ref: 7a9beb70edaebc1f8db38e1e1a615a06f07dd539
title: "Fix shallow checkout of Odoo repo"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id: 01a27423-1fac-7798-8b14-9a28b6042222
action: execute
state: completed
date_completed: 2026-12-14
harness: pi
provider: mistral
model: deepseek-v4-1-flash-1017
sandbox: none
input_tokens: 138525
output_tokens: 28111
---

# Fix shallow checkout of Odoo repo

Note: @Clanker refers to the "ai agent" (you) who is working on this prompt file.

@Clanker when working on this prompt file, make sure to:

- Read the `AGENTS.md` to get an understanding of the project
- Read task section and prepare a list of todos
- Update the todo list while working on task

@Clanker When task is completed set frontmatter state to review. If you have access to session info add token count and session id. Prompt the author to verify the results.

## Task

I have issues with the `task checkout XX.0` and `task checkout-revisions YYYYMMDD` commands.

### Checkout

This command loads f.e. the `./versions/20.0/.gitmodules` file and then uses `clone-git-folder` and `checkout-git-folder` to checkout the target commit.

The `./odoo` and `./enterprise` repo are special case. I want to manage this as shallow clones.

However, the current state of these repos does not look right. I assume that shallow + branch + specific commit is a problem.

To update the repos I run `task pull-git-folder 20.0 .` and then use `task save-version` to update the `.gitmodules` file.

Currently when I do this I the commit for odoo is `HEAD`.

Not that the `*-git-folder` commands are part of `~/taskfile.build` and have to work for other projects too.

To get started I want you to run the `checkout` command and see if the checked out repos are shallow + right commit + branch is set.

### Checkout Revision

Here are details of the command erros:

```bash
task checkout-revision 20.0.20261123
Export env vars of revisions/20.0.20261123
Update commit ref in .gitmodules
Set commit for odoo: 530bc2789e2f5df794cc30f6daa50624db65e5c0
Set commit for enterprise: f7de3c44d49b00d3545d1e806e43fdf045a7a78f
Checkout Odoo git repos...
fatal: unable to read tree (530bc2789e2f5df794cc30f6daa50624db65e5c0)
```

The `load-revision` command works fine.

When I try to resolve / update the `odoo` repo I end up in broken state:

```bash
[20.0][~/Odoo-Build/odoo]$ git pull
remote: Enumerating objects: 716, done.
remote: Counting objects: 100% (690/690), done.
remote: Compressing objects: 100% (96/96), done.
remote: Total 149 (delta 124), reused 69 (delta 53), pack-reused 0 (from 0)
Receiving objects: 100% (149/149), 95.02 KiB | 784.00 KiB/s, done.
Resolving deltas: 100% (124/124), completed with 74 local objects.
From github.com:odoo/odoo
 + 3cd2912ec1fd...8ab7ffd7fb5f 20.0              -> origin/20.0  (forced update)
 + 0c8b8795d7b2...769cebefdd69 master            -> origin/master  (forced update)
 + f8eebaa33ff9...40ed081160f6 saas-19.4         -> origin/saas-19.4  (forced update)
 + b9acdf58b657...1cc0c02c677a saas-20.1         -> origin/saas-20.1  (forced update)
   213b6ca21469..b5ee4bb9ba5a  staging.18.0      -> origin/staging.18.0
   0140296dcb90..120b9bcd9ce4  staging.19.0      -> origin/staging.19.0
   8ab7ffd7fb5f..52ac326eb1a1  staging.20.0      -> origin/staging.20.0
   769cebefdd69..8f1b126b9695  staging.master    -> origin/staging.master
   c791756ee97b..21e51570ae00  staging.saas-19.3 -> origin/staging.saas-19.3
   40ed081160f6..020f321e14bf  staging.saas-19.4 -> origin/staging.saas-19.4
   1cc0c02c677a..c8526d507a84  staging.saas-20.1 -> origin/staging.saas-20.1
   213b6ca21469..b5ee4bb9ba5a  tmp.18.0          -> origin/tmp.18.0
   0140296dcb90..120b9bcd9ce4  tmp.19.0          -> origin/tmp.19.0
   8ab7ffd7fb5f..52ac326eb1a1  tmp.20.0          -> origin/tmp.20.0
   769cebefdd69..8f1b126b9695  tmp.master        -> origin/tmp.master
   c791756ee97b..21e51570ae00  tmp.saas-19.3     -> origin/tmp.saas-19.3
   40ed081160f6..020f321e14bf  tmp.saas-19.4     -> origin/tmp.saas-19.4
   1cc0c02c677a..c8526d507a84  tmp.saas-20.1     -> origin/tmp.saas-20.1
Auto-merging MANIFEST.in
CONFLICT (add/add): Merge conflict in MANIFEST.in
Auto-merging addons/account/__init__.py
CONFLICT (add/add): Merge conflict in addons/account/__init__.py
Auto-merging addons/account/i18n/account.pot
CONFLICT (add/add): Merge conflict in addons/account/i18n/account.pot
Auto-merging addons/account/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/account/i18n/pt_BR.po
Auto-merging addons/account/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/account/i18n/zh_CN.po
Auto-merging addons/account/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/account/i18n/zh_TW.po
Auto-merging addons/account/report/__init__.py
CONFLICT (add/add): Merge conflict in addons/account/report/__init__.py
Auto-merging addons/account/security/account_security.xml
CONFLICT (add/add): Merge conflict in addons/account/security/account_security.xml
Auto-merging addons/account/wizard/__init__.py
CONFLICT (add/add): Merge conflict in addons/account/wizard/__init__.py
Auto-merging addons/account_payment/__init__.py
CONFLICT (add/add): Merge conflict in addons/account_payment/__init__.py
Auto-merging addons/account_payment/i18n/account_payment.pot
CONFLICT (add/add): Merge conflict in addons/account_payment/i18n/account_payment.pot
Auto-merging addons/account_payment/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/account_payment/i18n/pt_BR.po
Auto-merging addons/account_payment/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/account_payment/i18n/zh_CN.po
Auto-merging addons/account_payment/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/account_payment/i18n/zh_TW.po
Auto-merging addons/base_setup/__init__.py
CONFLICT (add/add): Merge conflict in addons/base_setup/__init__.py
Auto-merging addons/base_setup/i18n/base_setup.pot
CONFLICT (add/add): Merge conflict in addons/base_setup/i18n/base_setup.pot
Auto-merging addons/base_setup/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/base_setup/i18n/pt_BR.po
Auto-merging addons/base_setup/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/base_setup/i18n/zh_CN.po
Auto-merging addons/base_setup/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/base_setup/i18n/zh_TW.po
Auto-merging addons/board/__init__.py
CONFLICT (add/add): Merge conflict in addons/board/__init__.py
Auto-merging addons/board/i18n/board.pot
CONFLICT (add/add): Merge conflict in addons/board/i18n/board.pot
Auto-merging addons/board/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/board/i18n/pt_BR.po
Auto-merging addons/board/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/board/i18n/zh_CN.po
Auto-merging addons/board/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/board/i18n/zh_TW.po
Auto-merging addons/crm/__init__.py
CONFLICT (add/add): Merge conflict in addons/crm/__init__.py
Auto-merging addons/crm/i18n/crm.pot
CONFLICT (add/add): Merge conflict in addons/crm/i18n/crm.pot
Auto-merging addons/crm/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/crm/i18n/pt_BR.po
Auto-merging addons/crm/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/crm/i18n/zh_CN.po
Auto-merging addons/crm/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/crm/i18n/zh_TW.po
Auto-merging addons/crm/report/__init__.py
CONFLICT (add/add): Merge conflict in addons/crm/report/__init__.py
Auto-merging addons/crm/security/crm_security.xml
CONFLICT (add/add): Merge conflict in addons/crm/security/crm_security.xml
Auto-merging addons/crm/wizard/__init__.py
CONFLICT (add/add): Merge conflict in addons/crm/wizard/__init__.py
Auto-merging addons/delivery/__init__.py
CONFLICT (add/add): Merge conflict in addons/delivery/__init__.py
Auto-merging addons/delivery/i18n/delivery.pot
CONFLICT (add/add): Merge conflict in addons/delivery/i18n/delivery.pot
Auto-merging addons/delivery/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/delivery/i18n/pt_BR.po
Auto-merging addons/delivery/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/delivery/i18n/zh_CN.po
Auto-merging addons/delivery/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/delivery/i18n/zh_TW.po
Auto-merging addons/delivery/wizard/__init__.py
CONFLICT (add/add): Merge conflict in addons/delivery/wizard/__init__.py
Auto-merging addons/event/__init__.py
CONFLICT (add/add): Merge conflict in addons/event/__init__.py
Auto-merging addons/event/i18n/event.pot
CONFLICT (add/add): Merge conflict in addons/event/i18n/event.pot
Auto-merging addons/event/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/event/i18n/pt_BR.po
Auto-merging addons/event/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/event/i18n/zh_CN.po
Auto-merging addons/event/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/event/i18n/zh_TW.po
Auto-merging addons/event/security/event_security.xml
CONFLICT (add/add): Merge conflict in addons/event/security/event_security.xml
Auto-merging addons/hr/__init__.py
CONFLICT (add/add): Merge conflict in addons/hr/__init__.py
Auto-merging addons/hr/i18n/hr.pot
CONFLICT (add/add): Merge conflict in addons/hr/i18n/hr.pot
Auto-merging addons/hr/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/hr/i18n/pt_BR.po
Auto-merging addons/hr/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/hr/i18n/zh_CN.po
Auto-merging addons/hr/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/hr/i18n/zh_TW.po
Auto-merging addons/hr/security/hr_security.xml
CONFLICT (add/add): Merge conflict in addons/hr/security/hr_security.xml
Auto-merging addons/hr_attendance/__init__.py
CONFLICT (add/add): Merge conflict in addons/hr_attendance/__init__.py
Auto-merging addons/hr_attendance/i18n/hr_attendance.pot
CONFLICT (add/add): Merge conflict in addons/hr_attendance/i18n/hr_attendance.pot
Auto-merging addons/hr_attendance/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/hr_attendance/i18n/pt_BR.po
Auto-merging addons/hr_attendance/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/hr_attendance/i18n/zh_CN.po
Auto-merging addons/hr_attendance/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/hr_attendance/i18n/zh_TW.po
Auto-merging addons/hr_expense/__init__.py
CONFLICT (add/add): Merge conflict in addons/hr_expense/__init__.py
Auto-merging addons/hr_expense/i18n/hr_expense.pot
CONFLICT (add/add): Merge conflict in addons/hr_expense/i18n/hr_expense.pot
Auto-merging addons/hr_expense/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/hr_expense/i18n/pt_BR.po
Auto-merging addons/hr_expense/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/hr_expense/i18n/zh_CN.po
Auto-merging addons/hr_expense/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/hr_expense/i18n/zh_TW.po
Auto-merging addons/hr_holidays/__init__.py
CONFLICT (add/add): Merge conflict in addons/hr_holidays/__init__.py
Auto-merging addons/hr_holidays/i18n/hr_holidays.pot
CONFLICT (add/add): Merge conflict in addons/hr_holidays/i18n/hr_holidays.pot
Auto-merging addons/hr_holidays/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/hr_holidays/i18n/pt_BR.po
Auto-merging addons/hr_holidays/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/hr_holidays/i18n/zh_CN.po
Auto-merging addons/hr_holidays/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/hr_holidays/i18n/zh_TW.po
Auto-merging addons/hr_holidays/report/__init__.py
CONFLICT (add/add): Merge conflict in addons/hr_holidays/report/__init__.py
Auto-merging addons/hr_holidays/report/holidays_summary_report.py
CONFLICT (add/add): Merge conflict in addons/hr_holidays/report/holidays_summary_report.py
Auto-merging addons/hr_holidays/wizard/__init__.py
CONFLICT (add/add): Merge conflict in addons/hr_holidays/wizard/__init__.py
Auto-merging addons/hr_timesheet/__init__.py
CONFLICT (add/add): Merge conflict in addons/hr_timesheet/__init__.py
Auto-merging addons/hr_timesheet/i18n/hr_timesheet.pot
CONFLICT (add/add): Merge conflict in addons/hr_timesheet/i18n/hr_timesheet.pot
Auto-merging addons/hr_timesheet/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/hr_timesheet/i18n/pt_BR.po
Auto-merging addons/hr_timesheet/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/hr_timesheet/i18n/zh_CN.po
Auto-merging addons/hr_timesheet/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/hr_timesheet/i18n/zh_TW.po
Auto-merging addons/hr_timesheet/report/__init__.py
CONFLICT (add/add): Merge conflict in addons/hr_timesheet/report/__init__.py
Auto-merging addons/hr_timesheet/wizard/__init__.py
CONFLICT (add/add): Merge conflict in addons/hr_timesheet/wizard/__init__.py
Auto-merging addons/l10n_be/__init__.py
CONFLICT (add/add): Merge conflict in addons/l10n_be/__init__.py
Auto-merging addons/l10n_be/i18n/l10n_be.pot
CONFLICT (add/add): Merge conflict in addons/l10n_be/i18n/l10n_be.pot
Auto-merging addons/l10n_fr/__init__.py
CONFLICT (add/add): Merge conflict in addons/l10n_fr/__init__.py
Auto-merging addons/l10n_fr/i18n/l10n_fr.pot
CONFLICT (add/add): Merge conflict in addons/l10n_fr/i18n/l10n_fr.pot
Auto-merging addons/l10n_lu/__init__.py
CONFLICT (add/add): Merge conflict in addons/l10n_lu/__init__.py
Auto-merging addons/l10n_lu/i18n/l10n_lu.pot
CONFLICT (add/add): Merge conflict in addons/l10n_lu/i18n/l10n_lu.pot
Auto-merging addons/mrp/__init__.py
CONFLICT (add/add): Merge conflict in addons/mrp/__init__.py
Auto-merging addons/mrp/i18n/mrp.pot
CONFLICT (add/add): Merge conflict in addons/mrp/i18n/mrp.pot
Auto-merging addons/mrp/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/mrp/i18n/pt_BR.po
Auto-merging addons/mrp/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/mrp/i18n/zh_CN.po
Auto-merging addons/mrp/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/mrp/i18n/zh_TW.po
Auto-merging addons/mrp/report/__init__.py
CONFLICT (add/add): Merge conflict in addons/mrp/report/__init__.py
Auto-merging addons/mrp/security/mrp_security.xml
CONFLICT (add/add): Merge conflict in addons/mrp/security/mrp_security.xml
Auto-merging addons/mrp/wizard/__init__.py
CONFLICT (add/add): Merge conflict in addons/mrp/wizard/__init__.py
Auto-merging addons/mrp_repair/__init__.py
CONFLICT (add/add): Merge conflict in addons/mrp_repair/__init__.py
Auto-merging addons/mrp_repair/i18n/mrp_repair.pot
CONFLICT (add/add): Merge conflict in addons/mrp_repair/i18n/mrp_repair.pot
Auto-merging addons/mrp_repair/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/mrp_repair/i18n/pt_BR.po
Auto-merging addons/mrp_repair/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/mrp_repair/i18n/zh_CN.po
Auto-merging addons/mrp_repair/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/mrp_repair/i18n/zh_TW.po
Auto-merging addons/point_of_sale/__init__.py
CONFLICT (add/add): Merge conflict in addons/point_of_sale/__init__.py
Auto-merging addons/point_of_sale/i18n/point_of_sale.pot
CONFLICT (add/add): Merge conflict in addons/point_of_sale/i18n/point_of_sale.pot
Auto-merging addons/point_of_sale/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/point_of_sale/i18n/pt_BR.po
Auto-merging addons/point_of_sale/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/point_of_sale/i18n/zh_CN.po
Auto-merging addons/point_of_sale/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/point_of_sale/i18n/zh_TW.po
Auto-merging addons/point_of_sale/report/__init__.py
CONFLICT (add/add): Merge conflict in addons/point_of_sale/report/__init__.py
Auto-merging addons/point_of_sale/report/pos_invoice.py
CONFLICT (add/add): Merge conflict in addons/point_of_sale/report/pos_invoice.py
Auto-merging addons/point_of_sale/security/point_of_sale_security.xml
CONFLICT (add/add): Merge conflict in addons/point_of_sale/security/point_of_sale_security.xml
Auto-merging addons/point_of_sale/wizard/__init__.py
CONFLICT (add/add): Merge conflict in addons/point_of_sale/wizard/__init__.py
Auto-merging addons/product/__init__.py
CONFLICT (add/add): Merge conflict in addons/product/__init__.py
Auto-merging addons/product/i18n/product.pot
CONFLICT (add/add): Merge conflict in addons/product/i18n/product.pot
Auto-merging addons/product/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/product/i18n/pt_BR.po
Auto-merging addons/product/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/product/i18n/zh_CN.po
Auto-merging addons/product/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/product/i18n/zh_TW.po
Auto-merging addons/product/report/__init__.py
CONFLICT (add/add): Merge conflict in addons/product/report/__init__.py
Auto-merging addons/product/security/product_security.xml
CONFLICT (add/add): Merge conflict in addons/product/security/product_security.xml
Auto-merging addons/product/wizard/__init__.py
CONFLICT (add/add): Merge conflict in addons/product/wizard/__init__.py
Auto-merging addons/product_margin/__init__.py
CONFLICT (add/add): Merge conflict in addons/product_margin/__init__.py
Auto-merging addons/product_margin/i18n/product_margin.pot
CONFLICT (add/add): Merge conflict in addons/product_margin/i18n/product_margin.pot
Auto-merging addons/product_margin/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/product_margin/i18n/pt_BR.po
Auto-merging addons/product_margin/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/product_margin/i18n/zh_CN.po
Auto-merging addons/product_margin/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/product_margin/i18n/zh_TW.po
Auto-merging addons/product_margin/wizard/__init__.py
CONFLICT (add/add): Merge conflict in addons/product_margin/wizard/__init__.py
Auto-merging addons/project/__init__.py
CONFLICT (add/add): Merge conflict in addons/project/__init__.py
Auto-merging addons/project/i18n/project.pot
CONFLICT (add/add): Merge conflict in addons/project/i18n/project.pot
Auto-merging addons/project/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/project/i18n/pt_BR.po
Auto-merging addons/project/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/project/i18n/zh_CN.po
Auto-merging addons/project/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/project/i18n/zh_TW.po
Auto-merging addons/project/report/__init__.py
CONFLICT (add/add): Merge conflict in addons/project/report/__init__.py
Auto-merging addons/project/security/project_security.xml
CONFLICT (add/add): Merge conflict in addons/project/security/project_security.xml
Auto-merging addons/project/wizard/__init__.py
CONFLICT (add/add): Merge conflict in addons/project/wizard/__init__.py
Auto-merging addons/project_mrp/__init__.py
CONFLICT (add/add): Merge conflict in addons/project_mrp/__init__.py
Auto-merging addons/project_mrp/i18n/project_mrp.pot
CONFLICT (add/add): Merge conflict in addons/project_mrp/i18n/project_mrp.pot
Auto-merging addons/project_mrp/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/project_mrp/i18n/pt_BR.po
Auto-merging addons/project_mrp/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/project_mrp/i18n/zh_CN.po
Auto-merging addons/project_mrp/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/project_mrp/i18n/zh_TW.po
Auto-merging addons/purchase/__init__.py
CONFLICT (add/add): Merge conflict in addons/purchase/__init__.py
Auto-merging addons/purchase/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/purchase/i18n/pt_BR.po
Auto-merging addons/purchase/i18n/purchase.pot
CONFLICT (add/add): Merge conflict in addons/purchase/i18n/purchase.pot
Auto-merging addons/purchase/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/purchase/i18n/zh_CN.po
Auto-merging addons/purchase/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/purchase/i18n/zh_TW.po
Auto-merging addons/purchase/report/__init__.py
CONFLICT (add/add): Merge conflict in addons/purchase/report/__init__.py
Auto-merging addons/purchase/security/purchase_security.xml
CONFLICT (add/add): Merge conflict in addons/purchase/security/purchase_security.xml
Auto-merging addons/purchase/wizard/__init__.py
CONFLICT (add/add): Merge conflict in addons/purchase/wizard/__init__.py
Auto-merging addons/sale/__init__.py
CONFLICT (add/add): Merge conflict in addons/sale/__init__.py
Auto-merging addons/sale/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/sale/i18n/pt_BR.po
Auto-merging addons/sale/i18n/sale.pot
CONFLICT (add/add): Merge conflict in addons/sale/i18n/sale.pot
Auto-merging addons/sale/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/sale/i18n/zh_CN.po
Auto-merging addons/sale/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/sale/i18n/zh_TW.po
Auto-merging addons/sale/report/__init__.py
CONFLICT (add/add): Merge conflict in addons/sale/report/__init__.py
Auto-merging addons/sale/wizard/__init__.py
CONFLICT (add/add): Merge conflict in addons/sale/wizard/__init__.py
Auto-merging addons/sale_crm/__init__.py
CONFLICT (add/add): Merge conflict in addons/sale_crm/__init__.py
Auto-merging addons/sale_crm/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/sale_crm/i18n/pt_BR.po
Auto-merging addons/sale_crm/i18n/sale_crm.pot
CONFLICT (add/add): Merge conflict in addons/sale_crm/i18n/sale_crm.pot
Auto-merging addons/sale_crm/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/sale_crm/i18n/zh_CN.po
Auto-merging addons/sale_crm/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/sale_crm/i18n/zh_TW.po
Auto-merging addons/sale_crm/wizard/__init__.py
CONFLICT (add/add): Merge conflict in addons/sale_crm/wizard/__init__.py
Auto-merging addons/stock/__init__.py
CONFLICT (add/add): Merge conflict in addons/stock/__init__.py
Auto-merging addons/stock/i18n/pt_BR.po
CONFLICT (add/add): Merge conflict in addons/stock/i18n/pt_BR.po
Auto-merging addons/stock/i18n/stock.pot
CONFLICT (add/add): Merge conflict in addons/stock/i18n/stock.pot
Auto-merging addons/stock/i18n/zh_CN.po
CONFLICT (add/add): Merge conflict in addons/stock/i18n/zh_CN.po
Auto-merging addons/stock/i18n/zh_TW.po
CONFLICT (add/add): Merge conflict in addons/stock/i18n/zh_TW.po
Auto-merging addons/stock/report/__init__.py
CONFLICT (add/add): Merge conflict in addons/stock/report/__init__.py
Auto-merging addons/stock/security/stock_security.xml
CONFLICT (add/add): Merge conflict in addons/stock/security/stock_security.xml
Auto-merging addons/stock/wizard/__init__.py
CONFLICT (add/add): Merge conflict in addons/stock/wizard/__init__.py
Auto-merging setup.cfg
CONFLICT (add/add): Merge conflict in setup.cfg
Auto-merging setup.py
CONFLICT (add/add): Merge conflict in setup.py
error: could not apply e10cefc4c990... 5.0.0
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
hint: Disable this message with "git config set advice.mergeConflict false"
Could not apply e10cefc4c990... # 5.0.0
*[8ab7ffd7fb5f][~/Odoo-Build/odoo]
```

Please check how the local branch is actually tracked. It should not reassigned to a commit.

## Worklog

Root cause was the shared `git-folder` helpers, not the Odoo `task` alone.

- `checkout-git-folder` ran `git switch <branch> && git reset --hard <commit>`, so the local `20.0`
branch was grafted onto the pinned commit (`[ahead 212531, behind 1]`). The next
`pull-git-folder` forced `origin/20.0` and started a rebase of `5.0.0`, producing the
`CONFLICT (add/add)` state. Pinned folders are now checked out **detached** and never get a
branch moved.
- `checkout-revision` called bare `git -C odoo checkout <sha>`, which fails on a shallow clone
with `fatal: unable to read tree`. A new `bin/fetch-git-commit` provides `_has-commit`,
`_fetch-commit` (fetch by sha, then deepen, then unshallow) and `_checkout-commit`, used by both
`checkout-revision`/`create-revision` and `checkout-git-folder`.
- `switch-git-folder` now always sets `branch.<name>.remote/merge`, so `git pull` has an upstream.
- `pull-git-folder` skips detached folders and branches without upstream instead of pulling into them.
- `clone-git-folder` passes `--branch` for shallow clones too (it cloned the default branch before).
- `save-git-folder` resolves `HEAD^{commit}` so `.gitmodules` gets a hash.

Verified: fresh shallow clone checkout of a pinned older commit succeeds; switch + pull results in
`0 0` divergence and no rebase; `task checkout 20.0` and `task checkout-revision 20.0.20261123`
both land on the exact refs. `save-version` writes real hashes.

Files: `~/taskfile.build/bin/{checkout-git-folder,clone-git-folder,pull-git-folder,save-git-folder,switch-git-folder,list-git-folder}`,
new `~/taskfile.build/bin/fetch-git-commit`, `~/taskfile.build/docs/library.md`, `task`, `CHANGELOG.md`.

Follow-up during review: `list-git-folder` printed `detached` for every pinned folder. It now reports
the tracked branch name (`.gitmodules` branch, else the first branch containing HEAD). `pull-git-folder`
still skips detached folders with `Switch to <branch> first`, so the workflow is
`checkout` → `switch-git-folder` → `pull-git-folder` → `save-version` → `checkout`.

Note: `revisions/20.0` still contains `ODOO_REF=20.0` (a branch name, not a commit). `task checkout`
uses that file, so `.gitmodules` briefly ended up with `commit = 20.0`. Untouched intentionally —
the revision files are yours to decide on.

Known open issue: the `Test Project` CI job cannot clone `odoo/enterprise` because the workflow has no
SSH credentials. Separate from this task.

@Clanker If author confirms results set frontmatter state to completed, otherwise to aborted. Update date, harness, sandbox, provider and model. If you have access to session info update token count. Finally, update the changelog with the most important changes.
