---
title: REPLICATED Encoding
abbrev: REPLICATED Encoding
docname: draft-haynes-nfsv4-flexfiles-v2-replicated-latest
category: std
date: {DATE}
consensus: false
ipr: trust200902
area: Web and Internet Transport
workgroup: Network File System Version 4
keyword: Internet-Draft
stand_alone: true
pi:
- toc
- sortrefs
- symrefs
- docmapping
- comments
venue:
  group: Network File System Version 4
  type: Working Group
  mail: nfsv4@ietf.org
  arch: https://mailarchive.ietf.org/arch/browse/nfsv4/
  github: loghyr/flexfiles-v2-replicated
author:
- ins: T. Haynes
  name: Thomas Haynes
  email: loghyr@gmail.com
  org: Hammerspace
normative:
  I-D.haynes-nfsv4-flexfiles-v2-encoding-registry:
    title: Encoding Framework and Registry
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-encoding-registry-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-encoding-registry-00
    display: ENCODINGS
informative:
  I-D.haynes-nfsv4-flexfiles-v2-requirements:
    title: Requirements and Rationale for the Flexible File Version 2 Layout
      Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-requirements-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-requirements-00
    display: REQUIREMENTS
submissiontype: IETF

--- abstract

This document specifies the REPLICATED encoding on byte blocks.

--- note_Note_to_Readers

This is an individual submission and does not reflect Working Group
consensus. Source and discussion information appear above.

--- middle

# Introduction

An encoding maps input bytes to an ordered collection of output shards.
Consuming protocols define parameter
carriage, framing, placement, access control, and repair operations.

In this document, k and m denote data and redundancy shard counts;
replication uses N for the copy count. The design motivation is
recorded in {{I-D.haynes-nfsv4-flexfiles-v2-requirements}}.

The encoding framework and registry are defined in
{{I-D.haynes-nfsv4-flexfiles-v2-encoding-registry}}.

# Requirements Language

{::boilerplate bcp14-tagged}

# REPLICATED Encoding {#sec-encoding-replicated}

REPLICATED maps an input block D to N byte-identical output shards,
where N is a positive replica count. Output slots are numbered
0 through N-1; each contains D with its original length and byte order.
The transformation adds no parity, padding, header, or checksum bytes.

Any one intact output shard reconstructs the input by copying its
bytes. The encoding tolerates loss of up to N-1 replicas when one
intact copy remains. It does not itself identify which copy is intact
when surviving copies disagree; a consuming protocol supplies any
integrity and version-selection rules it requires.

For an input of L bytes, each output is L bytes and total encoded
storage is N times L. Empty inputs produce N empty outputs.
Replica placement, envelopes, access control, write coordination,
and repair operations are consuming-protocol bindings.

# Security Considerations

Redundancy does not authenticate an encoder or establish the integrity
of reconstructed content. These transformations supply no access
control, transport protection, or version-selection mechanism.
Consuming protocols provide those mechanisms where required.

Implementations MUST validate parameter bounds, shard indices, lengths,
and arithmetic before allocating buffers or processing encoded input.
Resource limits MUST account for the encoded output and reconstruction
working space. Invalid input MUST NOT cause unchecked allocation or
out-of-bounds access.

# IANA Considerations

This document supplies the encoding specification for values
5 (FFV2_ENCODING_REPLICATED)
in the registry established by
{{I-D.haynes-nfsv4-flexfiles-v2-encoding-registry}}. The registry
document contains the initial assignment table.

--- back

# Acknowledgments
{:numbered="false"}

The contributors to the original flexible file v2 layout draft
made these specifications possible. The full acknowledgments
appear in {{I-D.haynes-nfsv4-flexfiles-v2-requirements}}.
