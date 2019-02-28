Associations of a given object to numerous other data-products can be obtained through the `proxy::getCollection` methods. This page gives a quick overview of how these tools work.

To use proxys:

```c++
#include "lardata/RecoBaseProxy/ProxyBase.h"
```

The example below shows how to grab, using proxys, the clusters, showers, tracks and metadata associated to PFParticles in the event.

First, definitions for the proxys need to be included in `SelectionTools/SelectionToolBase.h`

```c++
using ProxyPfpColl_t = decltype(proxy::getCollection<std::vector<recob::PFParticle> >(
                               std::declval<art::Event>(),std::declval<art::InputTag>(),
                               proxy::withAssociated<larpandoraobj::PFParticleMetadata(std::declval<art::InputTag>()),
                               proxy::withAssociated<recob::Cluster>(std::declval<art::InputTag>()),
                               proxy::withAssociated<recob::Track>(std::declval<art::InputTag>()),
                               proxy::withAssociated<recob::Vertex>(std::declval<art::InputTag>()),
                               proxy::withAssociated<recob::Shower>(std::declval<art::InputTag>())) );
using ProxyPfpElem_t = ProxyPfpColl_t::element_proxy_t;
```

```c++
// grab PFParticles in event                                                                                                                                                                              
selection::ProxyPfpColl_t const& pfp_proxy = proxy::getCollection<std::vector<recob::PFParticle>>
                                          (e,fPFPproducer,
                                          proxy::withAssociated<larpandoraobj::PFParticleMetadata>(fPFPproducer),
                                          proxy::withAssociated<recob::Cluster>(fCLSproducer),
                                          proxy::withAssociated<recob::Track>(fTRKproducer),
                                          proxy::withAssociated<recob::Vertex>(fVTXproducer),
                                          proxy::withAssociated<recob::Shower>(fSHRproducer));
```