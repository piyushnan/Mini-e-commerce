import Link from 'next/link'
import { useCart } from '../store/useCart'


export default function Header(){
const items = useCart(state => state.items)
const count = items.reduce((s,i)=>s+i.qty,0)
return (
<header className="bg-white shadow-md">
<div className="mx-auto max-w-6xl px-6 py-4 flex justify-between items-center">
<Link href="/"><a className="font-bold text-2xl text-blue-700">MiniShop</a></Link>
<nav className="flex gap-5 items-center">
<Link href="/cart"><a className="px-4 py-2 border rounded hover:bg-blue-600 hover:text-white transition">Cart ({count})</a></Link>
</nav>
</div>
</header>
)
}
export default function ProductCard({product, onAdd}){
return (
<div className="border rounded-lg p-4 bg-white shadow hover:shadow-lg transition">
<img src={product.image} alt={product.name} className="h-48 w-full object-cover rounded-md mb-4" />
<h3 className="font-semibold text-lg">{product.name}</h3>
<p className="text-gray-600 text-sm mb-2">{product.description}</p>
<div className="flex justify-between items-center mt-2">
<div className="font-bold text-blue-700">₹{product.price}</div>
<button onClick={()=>onAdd(product)} className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700 transition">Add</button>
</div>
</div>
)
}
import { useState } from 'react'
import Header from '../components/Header'
import ProductCard from '../components/ProductCard'
import { useCart } from '../store/useCart'


export default function Home({ products }){
const add = useCart(state => state.add)
const [search, setSearch] = useState('')


const filtered = products.filter(p => p.name.toLowerCase().includes(search.toLowerCase()))


return (
<div>
<Header />
<main className="max-w-6xl mx-auto p-6">
<input type="text" placeholder="Search products..." value={search} onChange={e=>setSearch(e.target.value)} className="w-full mb-6 p-2 border rounded" />
<div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
{filtered.map(p => (
<ProductCard key={p._id} product={p} onAdd={add} />
))}
</div>
</main>
</div>
)
}
