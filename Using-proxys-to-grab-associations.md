Associations of a given object to numerous other data-products can be obtained through the `proxy::getCollection` methods. This page gives a quick overview of how these tools work.

To use proxys:

```c++
#include "lardata/RecoBaseProxy/ProxyBase.h"
```

The example below shows how to grab, using proxys, the tracks associated to PFParticles in the event.

First, definitions for the proxys need to be included in `SelectionTools/SelectionToolBase.h`

```c++
using ProxyPfpColl_t = decltype(proxy::getCollection<std::vector<recob::PFParticle> >(
                               std::declval<art::Event>(),std::declval<art::InputTag>(),
                               proxy::withAssociated<recob::Track>(std::declval<art::InputTag>()));
using ProxyPfpElem_t = ProxyPfpColl_t::element_proxy_t;
```

```c++
// grab PFParticles in event                                                                                                                                                                              
selection::ProxyPfpColl_t const& pfp_proxy = proxy::getCollection<std::vector<recob::PFParticle>>(
                                             e,fPFPproducer,
                                             proxy::withAssociated<recob::Track>(fTRKproducer));
```

With this, one can grab the associations as follows:

```c++
for (const ProxyPFPElem_t& pfp_pxy : pfp_proxy) {
    const auto& tracks = pfp_pxy.get<recob::Track>(); // this returns a vector of track pointers associated to the pfp
    for (size_t t=0; t < tracks.size(); t++) {
        auto trk = tracks.at(0);
        std::cout << "This track has length : " << trk->Length() << std::endl;
    }
}
```