---
title: REPLICATED Encoding for the Flexible File Version 2 Layout Type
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
  I-D.haynes-nfsv4-flexfiles-v2:
    title: Parallel NFS (pNFS) Flexible File Layout Version 2
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-10
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-10
    display: BASE
  I-D.haynes-nfsv4-flexfiles-v2-chunks:
    title: Chunk Substrate and Operations for the Flexible File Version 2 Layout
      Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-chunks-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-chunks-00
    display: CHUNKS
  I-D.haynes-nfsv4-flexfiles-v2-encoding-registry:
    title: Encoding Framework and Registry for the Flexible File Version 2 Layout
      Type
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

This document specifies the REPLICATED encoding for the Flexible File Version 2 Layout Type.
It is part of a family of specifications extending Parallel NFS
(pNFS), which separates metadata management from data access.

--- note_Note_to_Readers

This is an individual submission and does not reflect Working Group
consensus. Source and discussion information appear above.

--- middle

# Introduction

Parallel NFS (pNFS) separates file metadata management from data
access on storage devices. This document specifies the REPLICATED encoding for the Flexible File Version 2 Layout Type.

The layout and chunk protocol are specified in
{{I-D.haynes-nfsv4-flexfiles-v2}} and
{{I-D.haynes-nfsv4-flexfiles-v2-chunks}}.

The encoding framework and registry are specified in
{{I-D.haynes-nfsv4-flexfiles-v2-encoding-registry}}.

# Requirements Language

{::boilerplate bcp14-tagged}

# FFV2_ENCODING_REPLICATED {#sec-encoding-replicated}

FFV2_ENCODING_REPLICATED is the chunked-with-integrity peer of
PASSTHROUGH.  The chunk produced for each replica is the
application data verbatim -- no transform, no parity shards --
but it travels on the wire and is stored on the data server
through CHUNK_WRITE / CHUNK_READ and so carries every integrity
property the encoded encoding types carry.

What FFV2_ENCODING_REPLICATED keeps from the mirror model:

-  Zero encoding compute at the client.  Each replica's chunk is
   the input bytes; there is no transform to apply on write and
   nothing to decode on read.
-  Storage cost of N x payload, where N is the replica count.
   Mirroring trades storage for redundancy without the
   reconstruction machinery that erasure coding requires.
-  Reading any one intact replica is sufficient.  If a replica
   fails to verify (see below), the client tries another.

What FFV2_ENCODING_REPLICATED adds beyond PASSTHROUGH, by virtue
of using CHUNK_WRITE and CHUNK_READ:

-  Per-chunk checksum on write and on read.  The CRC is computed
   by the client over the chunk header and chunk payload with
   the checksum field itself treated as zero
   ({{Section 10.7 of I-D.haynes-nfsv4-flexfiles-v2-chunks}}), sent on the wire with the chunk,
   recomputed by the data server before storing, and
   recomputed again from disk by the data server on every
   CHUNK_READ.  Wire-level bit flips are caught before the
   chunk is stored; on-disk bit rot is caught the next time
   the chunk is read.
-  Per-chunk repair granularity.  When one replica's CRC fails
   to verify and another replica's verifies, the repair unit
   is the chunk, not the file: CHUNK_READ the good replica,
   CHUNK_WRITE to the bad replica, done.  No whole-file
   resilvering is required.
-  Per-chunk concurrent writer disambiguation.  Mirrored
   writes carry the same chunk_guard4 ({{Section 10.2 of I-D.haynes-nfsv4-flexfiles-v2-chunks}})
   the erasure encoding types do.  Two clients racing to write
   the same offset of the same file fan out to every replica
   with a guard pair (generation, owning-client short-id) per
   chunk; the CHUNK_FINALIZE step resolves which writer's
   chunk wins and the other writer observes a deterministic
   loss instead of an unresolved split-mirror.

What FFV2_ENCODING_REPLICATED is for: files where the deployment
wants integrity and replication without the storage savings or
the reconstruction story of erasure coding.  Small files that
do not exceed a single stripe, files whose access pattern is
read-mostly and where the N x storage cost is acceptable, and
files where the operator prefers the simplicity of "any one
replica is the file" over "k of (k + m) shards reconstruct the
file."  The coding choice is per-file; a deployment can mix
mirrored and erasure-coded files in the same namespace and
pick whichever fits each file's profile.

What FFV2_ENCODING_REPLICATED is not: a substitute for erasure
coding when storage efficiency or multi-replica fault tolerance
matters.  An N-way mirror tolerates up to N-1 replica losses
but costs N x the payload; a (k, m) erasure coding tolerates m
losses at (k + m)/k x the payload.  Both have per-chunk
integrity under this document; the choice is the
cost-vs-tolerance one.

# Security Considerations

An encoding provides redundancy against data loss. It does not
authenticate a writer or establish the integrity of reconstructed
data. The chunk checksum, authorization, and repair validation
requirements in {{I-D.haynes-nfsv4-flexfiles-v2-chunks}} and
{{I-D.haynes-nfsv4-flexfiles-v2}} apply to each encoding defined here.
An implementation validates the layout's geometry and bounds
before allocating buffers or processing encoded data.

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
