# Tools

Each description below is the one the server returns from `tools/list`. Which tools a client sees depends on whether
it sends a token, and which one: see the table in [README.md](README.md#tools).

## `calculate_vat`: Calculate German VAT

Available without a token, with a read-only token, with a read-write token. Changes your account: no.

Parameters: `amount` (required), `rate` (required), `basis` (required).

Converts between net, tax and gross for a given VAT rate, in either direction.

Give an amount and say whether it is net or gross, and you get all three figures back
rounded to the cent. Germany's rates are 19 % (standard) and 7 % (reduced), but any
rate from 0 to 100 is accepted, so this also works for an Austrian or French invoice.

Rounding is half-away-from-zero, the convention invoices and tax authorities use, and
the three returned figures always reconcile: net plus tax equals gross exactly, with
no cent left over from rounding each separately.

What this does NOT do: it does not decide which rate applies to a supply, handle more
than one rate at a time, or know anything about reverse charge, intra-community supply
or the Kleinunternehmer rules. It is arithmetic, not tax advice.

## `check_leitweg_id`: Check a Leitweg-ID

Available without a token, with a read-only token, with a read-write token. Changes your account: no.

Parameters: `leitwegId` (required).

Checks a German Leitweg-ID — the routing identifier that goes in BT-10 of an
XRechnung to a public authority. An invoice to a German public body with a wrong or
missing Leitweg-ID is rejected, so this is worth checking before building a document.

It verifies the structure (Grobadressierung of 2 to 12 digits, an optional
Feinadressierung of up to 30 alphanumerics, then two check digits) and recomputes the
ISO/IEC 7064 MOD 97-10 check digit, the same procedure an IBAN uses. When the check
digits are wrong it returns the ones the address parts actually imply, so the value
can be corrected rather than merely rejected. It also names the Bundesland the leading
two digits point at, or Bund for the federation.

One real limit: the check digit is computed over the address parts with the hyphens
removed, which is what KoSIT specifies, so it CANNOT detect a hyphen in the wrong
place. '04011000-1234512345-06' and '040110001-234512345-06' both pass. That is the
specification's behaviour, not a defect here.

What this does NOT do: it does not confirm that the ID belongs to a real authority or
that they are reachable. It checks the number, not the recipient — there is no
directory lookup.

## `create_client`: Create a client

Available with a read-write token. Changes your account: yes.

Parameters: `client` (required).

Creates a client in your InkVoice workspace and returns the full created record,
including the id you will need for create_invoice_draft.

Only a name is required. Currency defaults to your workspace's own, which is what
almost every client is billed in — pass it only when this client differs.

Everything else is optional, but a client you intend to send an XRechnung to needs an
email address and a full postal address: the recipient's validator rejects an XRechnung
without them, and export_xrechnung does not check. If the client has a VAT ID, give it
with its country code (DE123456789); a tax number without a country code is printed on
the PDF but not written into the e-invoice XML.

reminderSequenceId is optional too. It chooses the reminder sequence for this client's
invoices that have none of their own, and it sends nothing. No tool here creates or
lists sequences, so pass only an id that list_clients or get_invoice reported as
reminderSequenceId: an id that is not one of your workspace's sequences is refused, and
no client is created.

Pass noAutomaticReminders as true to stop all automatic mail for those invoices, the
built-in overdue email included; it cannot be combined with reminderSequenceId.

What this does NOT do: it does not check for duplicates, so search with list_clients
first if the person may already exist.

Requires a personal access token with read-write scope. This writes to your account.

## `create_invoice_draft`: Create a draft invoice

Available with a read-write token. Changes your account: yes.

Parameters: `invoice` (required).

Creates a DRAFT invoice in your InkVoice workspace and returns the full created
invoice, including its server-assigned number and computed totals.

It is always a draft. Nothing is sent, nobody is emailed, and the client is not
notified — the draft waits in InkVoice for a person to review and send it. There is
deliberately no tool here that sends, emails, cancels or deletes an invoice.

The invoice number is assigned by the server from the workspace's sequence. Do not
invent one and do not ask the user for one: the numbering must be gapless for GoBD,
and this tool has no field for it.

Amounts are used exactly as given and are never rounded here; the totals come back
computed so they can be checked against what was intended.

What this does NOT do: it does not create the client — call create_client or
list_clients first to get a clientId — and it does not upload files.

It sends no reminders. The optional reminderSequenceId only chooses which of your
reminder sequences applies once a person has sent the invoice; omit it and the client's
choice applies: its sequence, or no automatic reminders if it is set to none; a client
with no choice of its own follows your workspace default. No tool here creates or lists
sequences, so pass only an id that list_clients or get_invoice reported as
reminderSequenceId: an id that is not one of your workspace's sequences is refused, and
no draft is created.

Pass noAutomaticReminders as true to stop all automatic mail for this invoice, the
built-in overdue email included; it cannot be combined with reminderSequenceId.

Requires a personal access token with read-write scope. This writes to your account.

## `create_xrechnung`: Create an XRechnung

Available with a read-only token, with a read-write token. Changes your account: no.

Parameters: `invoice` (required).

Builds a German XRechnung 3.x electronic invoice (EN 16931, CII syntax) from invoice
details and returns the XML as text. This is the format German public-sector buyers
are legally required to receive, and that many private B2B buyers now ask for.

The EN 16931 business rules are checked before anything is built, and a rejected call
comes back naming the rules that failed and the business term (BT-xx) each concerns.
The ones worth getting right up front: tax category S requires a rate above 0 %,
categories Z, E and AE require exactly 0 %, E and AE additionally require a stated
exemption reason (BT-120), both parties need an email address because XRechnung
makes the electronic address (BT-34, BT-49) mandatory, and an IBAN (BT-84) is
required, because XRechnung makes payment instructions (BG-16) mandatory (BR-DE-1).
For a public-sector buyer, put their Leitweg-ID in buyerReference (BT-10) —
check_leitweg_id will verify it first.

What this does NOT do:
- It does not validate against the KoSIT Prüftool. It applies our reading of EN 16931,
  which is not the same thing as the Schematron suite a receiving portal runs. Use
  validate_einvoice for a second look, and the official validator before a deadline.
- It does not produce ZUGFeRD or Factur-X. There is no PDF and no embedded XML — this
  is a bare XML file. Use create_zugferd for the hybrid a private-sector B2B buyer
  usually wants.
- It handles ONE tax rate and one tax category for the whole invoice. A document
  mixing 19 % and 7 % lines is not expressible here.
- It does not send the invoice anywhere, and there is no Peppol.

Needs a personal access token (Authorization: Bearer inkv_...): without one, InkVoice
refuses the call.

Nothing is stored: no invoice record, no retained personal data.

## `create_zugferd`: Create a ZUGFeRD / Factur-X invoice

Available with a read-only token, with a read-write token. Changes your account: no.

Parameters: `invoice` (required).

Builds a ZUGFeRD 2.x / Factur-X hybrid invoice from the same details create_xrechnung
takes, and returns it as a PDF file.

A hybrid is one invoice stated twice in one file: a PDF/A-3 document a person reads,
carrying the same invoice inside it as EN 16931 XML a machine books. This is the
format private-sector German B2B buyers generally want, where XRechnung is what public
bodies require. If the recipient is a public authority and gave you a Leitweg-ID, you
want create_xrechnung instead.

The embedded XML declares plain EN 16931 — the profile ZUGFeRD calls COMFORT — not the
XRechnung CIUS, because that CIUS is a statement about public-sector procurement.

Validation is identical to create_xrechnung, except that the IBAN is optional here
(EN 16931 makes BG-16 optional): the same EN 16931 rules are applied before anything
is built, and a rejected call names the rules and business terms that failed.

What this does NOT do:
- The result is a binary PDF returned as an attachment. It is not text and there is
  nothing useful to read in it — do not try to quote or summarise its contents. Offer
  it to the user as a file.
- It does not validate against veraPDF or the Mustangproject validator. The document is
  built to be valid PDF/A-3 with the required Factur-X metadata, but that is our
  reading rather than a validator's verdict.
- It handles ONE tax rate and one tax category for the whole invoice, exactly as
  create_xrechnung does.
- It does not send the invoice anywhere, and there is no Peppol.
- There is no logo and no custom styling. The PDF uses the default invoice layout.

Needs a personal access token (Authorization: Bearer inkv_...): without one, InkVoice
refuses the call.

Nothing is stored: no invoice record, no retained personal data.

## `export_xrechnung`: Export an invoice as XRechnung

Available with a read-only token, with a read-write token. Changes your account: no.

Parameters: `invoiceId` (required).

Produces the XRechnung 3.x / EN 16931 electronic invoice (CII XML) for one of your
stored invoices, and returns the XML as text. This is the format German public-sector
buyers must receive and many private B2B buyers now ask for.

Unlike create_xrechnung, which builds a document from details you supply and stores
nothing, this exports an invoice that already exists in your workspace, with its real
invoice number and its client's details.

What this does NOT do:
- It does not validate against the KoSIT Prüftool. Run validate_einvoice for a second
  look, and the official validator before a deadline.
- It does not produce ZUGFeRD, and it does not send anything anywhere.
- It does not check the client's details; an invoice whose client lacks an email
  address or a full postal address produces XML the recipient's validator rejects.

Requires a personal access token. Read-only scope is enough — it changes nothing.

## `get_invoice`: Get an invoice

Available with a read-only token, with a read-write token. Changes your account: no.

Parameters: `invoiceId` (required).

Returns one invoice in full: every line item, the tax breakdown, the amount paid so far
and the balance still due, the client's details and the current status. Use it after
list_invoices when you need the detail behind a single invoice.

balanceDue is the total minus amountPaid at every status, so read it with status:
nobody owes anything on a draft or a cancelled invoice.

What this does NOT do: it does not list the individual payments (their dates, amounts
or methods), only their total as amountPaid. It does not produce a PDF, and it does not
produce the e-invoicing XML — export_xrechnung does that.

Requires a personal access token. Read-only scope is enough.

## `list_clients`: List clients

Available with a read-only token, with a read-write token. Changes your account: no.

Parameters: `search`, `page`, `pageSize`.

Lists the clients in your InkVoice workspace in alphabetical order by name, with their
contact details, address and default currency. Use it to find the client id that
create_invoice_draft needs, or to answer questions about who you work with.

Optionally filter with a search term, which matches the client's name or email.

What this does NOT do: it does not include invoices or totals per client — use
list_invoices with a clientId for that — and it cannot see another workspace.

Requires a personal access token. Read-only scope is enough.

## `list_invoices`: List invoices

Available with a read-only token, with a read-write token. Changes your account: no.

Parameters: `unpaidOnly`, `status`, `clientId`, `from`, `to`, `page`, `pageSize`.

Lists invoices in your InkVoice workspace with their status, totals, client and due
date. This is the tool for "who owes me money" and "what is overdue".

Two filters answer most questions:
- unpaidOnly: money actually owed to you — invoices that have been sent and are not
  yet settled, whether or not they are overdue. Drafts are NOT included: a draft has
  not been sent, so nobody owes anything on it. Use status "Draft" to find those.
- status: one exact state. "Overdue" is accepted here as a filter and means sent or
  part-paid past its due date — but it is not a state an invoice is ever *reported*
  in. Each invoice carries its payment state (Draft, Sent, Partial, Paid, Cancelled)
  and a separate isOverdue flag, because an invoice can be part-paid and late at the
  same time and one field cannot say both.

Combine them with clientId or a date range to narrow further.

What this does NOT do: it does not return line items — use get_invoice for one
invoice's full detail — and it does not total the results for you, so sum the amounts
rather than assuming a figure.

Requires a personal access token. Read-only scope is enough.

## `validate_einvoice`: Check an e-invoice

Available with a read-only token, with a read-write token. Changes your account: no.

Parameters: `xml` (required).

Reads an existing electronic invoice and reports what is wrong with it. Accepts
XRechnung and ZUGFeRD XML in either EN 16931 syntax — CII (used by XRechnung and
ZUGFeRD) and UBL — and reports the syntax and profile it found along with the
invoice's key fields, so it also answers "what is this file?".

It checks the rules behind most real rejections: BT-10 buyer reference present, and
its Leitweg-ID check digit when it looks like one; BT-34 and BT-49 electronic
addresses present; tax category S not used at 0 %; BT-120 exemption reason present
for categories E and AE; line amounts summing to BT-106; net plus tax equalling the
BT-112 gross; BT-115 amount due matching gross less prepaid; and the due date not
falling before the issue date.

What this does NOT do:
- It is NOT the KoSIT Prüftool and is not a substitute for it. It covers the rules
  that account for most rejections, not the full EN 16931 Schematron suite. A file
  that passes here can still be rejected by a Rechnungseingangsportal.
- It does not check the XSD schema, so a structurally invalid document may parse here.
- It reads XML only. A ZUGFeRD PDF must have its embedded XML extracted first — pass
  the XML, not the PDF.

Needs a personal access token (Authorization: Bearer inkv_...): without one, InkVoice
refuses the call.

Nothing is stored: the document is parsed in memory and discarded.
