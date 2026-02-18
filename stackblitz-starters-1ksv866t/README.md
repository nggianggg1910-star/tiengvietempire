/app
   layout.js
   page.js
   login/page.js
   register/page.js
   dashboard/page.js
   quiz/[id]/page.js
/lib
   supabase.js
   import { createClient } from '@supabase/supabase-js'

const supabaseUrl = 'https://oixezqjmtzfcudxrfyzq.supabase.co'
const supabaseAnonKey = 'sb_publishable_s-EcOaGZy3p__NlVVgtJuA_QMnKdodS'

export const supabase = createClient(supabaseUrl, supabaseAnonKey)
export const metadata = {
  title: "TIENGVIETEMPIRE",
};

export default function RootLayout({ children }) {
  return (
    <html lang="vi">
      <body style={{margin:0,fontFamily:"sans-serif"}}>
        {children}
      </body>
    </html>
  );
}
import Link from "next/link";

export default function Home() {
  return (
    <div style={{display:"flex",height:"100vh",justifyContent:"center",alignItems:"center",flexDirection:"column"}}>
      <h1>TIENGVIETEMPIRE</h1>
      <Link href="/login">Đăng nhập</Link>
      <Link href="/register">Đăng ký</Link>
    </div>
  );
}
"use client"
import { useState } from "react"
import { supabase } from "../../lib/supabase"
import { useRouter } from "next/navigation"

export default function Login(){
  const [email,setEmail]=useState("")
  const [password,setPassword]=useState("")
  const router=useRouter()

  const handleLogin=async()=>{
    const {error}=await supabase.auth.signInWithPassword({
      email,password
    })
    if(!error) router.push("/dashboard")
    else alert("Sai thông tin")
  }

  return(
    <div style={{display:"flex",flexDirection:"column",gap:10,padding:40}}>
      <h2>Đăng nhập</h2>
      <input placeholder="Email" onChange={e=>setEmail(e.target.value)}/>
      <input type="password" placeholder="Password" onChange={e=>setPassword(e.target.value)}/>
      <button onClick={handleLogin}>Login</button>
    </div>
  )
}
"use client"
import { useState } from "react"
import { supabase } from "../../lib/supabase"
import { useRouter } from "next/navigation"

export default function Register(){
  const [email,setEmail]=useState("")
  const [password,setPassword]=useState("")
  const router=useRouter()

  const handleRegister=async()=>{
    const {error}=await supabase.auth.signUp({
      email,password
    })
    if(!error) router.push("/dashboard")
    else alert("Lỗi đăng ký")
  }

  return(
    <div style={{display:"flex",flexDirection:"column",gap:10,padding:40}}>
      <h2>Đăng ký</h2>
      <input placeholder="Email" onChange={e=>setEmail(e.target.value)}/>
      <input type="password" placeholder="Password" onChange={e=>setPassword(e.target.value)}/>
      <button onClick={handleRegister}>Register</button>
    </div>
  )
}
"use client"
import Link from "next/link"

export default function Dashboard(){
  return(
    <div style={{display:"flex"}}>
      <div style={{width:250,background:"#111",color:"#fff",height:"100vh",padding:20}}>
        <h3>Chủ đề</h3>
        <Link href="/quiz/1">Chủ đề 1</Link><br/>
        <Link href="/quiz/2">Chủ đề 2</Link><br/>
        <Link href="/quiz/3">Chủ đề 3</Link><br/>
        <Link href="/quiz/4">Chủ đề 4</Link>
      </div>
      <div style={{padding:40}}>
        <h2>Chọn chủ đề để bắt đầu</h2>
      </div>
    </div>
  )
}
"use client"
import { useEffect,useState } from "react"
import { supabase } from "../../../lib/supabase"
import { useParams } from "next/navigation"

export default function Quiz(){
  const {id}=useParams()
  const [questions,setQuestions]=useState([])
  const [answers,setAnswers]=useState({})
  const [finished,setFinished]=useState(false)
  const [score,setScore]=useState(0)

  useEffect(()=>{
    fetchQuestions()
  },[])

  const fetchQuestions=async()=>{
    const {data}=await supabase
      .from("questions")
      .select("*")
      .eq("topic_id",id)
      .order("question_order",{ascending:true})
    setQuestions(data||[])
  }

  const submit=()=>{
    let correct=0
    questions.forEach(q=>{
      if(answers[q.id]===q.correct_answer) correct++
    })
    setScore(correct)
    setFinished(true)
  }

  return(
    <div style={{padding:40}}>
      <h2>Làm bài</h2>

      {!finished && questions.map(q=>(
        <div key={q.id} style={{marginBottom:20}}>
          <p>{q.question}</p>
          {["a","b","c","d"].map(opt=>(
            <div key={opt}>
              <input
                type="radio"
                name={q.id}
                onChange={()=>setAnswers({...answers,[q.id]:opt})}
              />
              {q["option_"+opt]}
            </div>
          ))}
        </div>
      ))}

      {!finished && <button onClick={submit}>Nộp bài</button>}

      {finished && (
        <div>
          <h3>Điểm: {score}/{questions.length}</h3>
        </div>
      )}
    </div>
  )
}