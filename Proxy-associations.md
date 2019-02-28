Associations of a given object to numerous other data-products can be obtained through the `proxy::getCollection` methods. This page gives a quick overview of how these tools work.

```c++
  // grab PFParticles in event                                                                                                                                                                              
  selection::ProxyPfpColl_t const& pfp_proxy = proxy::getCollection<std::vector<recob::PFParticle>>
                           (e,fPFPproducer,proxy::withAssociated<larpandoraobj::PFParticleMetadata>(fPFPproducer),
                            proxy::withAssociated<recob::Cluster>(fCLSproducer),
                            proxy::withAssociated<recob::Track>(fTRKproducer),
                            proxy::withAssociated<recob::Vertex>(fVTXproducer),
                            proxy::withAssociated<recob::Shower>(fSHRproducer));
```