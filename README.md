Part of [lexifina/global-law](https://github.com/lexifina/global-law). Companion to [lexifina/argentina-law](https://github.com/lexifina/argentina-law).

# Argentina: Corte Suprema de Justicia de la Nación (fallos)

Un archivo por sentencia, `csjn/<año>/<expediente>.md`, con encabezado YAML (fecha, expediente, carátula, fuente).
Un commit por sentencia, fechado (mediodía, hora de Buenos Aires) el día en que se dictó.

One file per decision of the Supreme Court, one commit per decision dated by the day it was decided. The texts are the
text layer of the PDFs the Court's Secretaría de Jurisprudencia publishes (sjconsulta.csjn.gov.ar), taken from Internet
Archive captures because the live site was unreachable (HTTP 504) when collected; each file and commit names both.
Since 2026-12-13 also from SAIJ (Sistema Argentino de Información Jurídica, Ministerio de Justicia, saij.gob.ar), a
secondary official source: its full text of the fallo, or the text layer of the PDF it publishes; such files carry
`saij_id` and `text_source`, and a decision already held from the Court's own site is not added twice.
Not published: decisions on family matters, minors, sexual offences, gender or domestic violence, and any decision
with anonymised or reserved parties. For anything that matters, read the original.
