**7/01/2026**
Before getting into the main topic :
    lets understand the Human Intelligence, AI , GEN AI, NN and DL

  **Human Intelligence :**

  Human intelligence is the complex ability to learn, reason, solve problems, adapt, and understand abstract concepts, involving cognitive functions like memory, perception, and decision-making, enabling effective interaction with the world through language, planning, and innovation, though its precise definition and measurement (like IQ) remain debated, with theories suggesting multiple types (e.g., emotional, spatial)

  **Artificial Intelligence:**
    
   It does the same exact things what human can do but without emotions, consciousness --it can learn , reason , solve problems and so on ...

  **GEN AI **
     It is a one kind of a AI -- where it can create content like text , video , audio , Doc etc, while traditional AI only for reasoning, analysis etc.

    **NN** :
        It is like a human brain without consiousness, where it is made up of thousands of transistors made by small workers and called has neurons 
          Each Neuron: 
               1. Listen to input , 2.Does small Calculation , 3.Passes the result forward.
         Example :
            A  NN is taught house prices
                  it sees: 1.Area 2.Bedrooms 3.Location  ---so over time , it learns : " bigger the house usually costs more"
     **DL** 
          Now coming to this we use n number of layers of neuron's to solve a problem 
           For instance, if we ask a NN "Look at the image and tell me what it is "   ---it struggles.
                 Because, image have millions of pixels , speech has waves , languages has meaning and content, this small brain (N) cant handle that --
            says complex.
       So, this is where the DL comes into picture with 1000s, millions of layers combine as layers :
                now, 1st layer learns simple things 
                     2nd one learn pattern and Deep layer learns meaning..
           
           **Correct Relationship of model**  :     
                            AI
                             └── Machine Learning (ML)
                                    └── Neural Networks (NN)
                                            └── Deep Learning (DL)

                 Neuron → NN → DL → ML (category) → AI (goal/system)

** 8/01/2026**
               **Tokens and Transformations :**

                   A token is a small, manageable unit of text that a machine can convert into numbers and process efficiently. 
                      and every LLM has different tokenized number rather then same also not exact number but example number than later processed and                   
                      get a result(prediction)..

                   While Tranformation -- Changing something from one form into another so it becomes more useful.                                        
              For instance: if we give a sentence to a model, -- " this is an apple "

                            model can understand numbers only , so that sentence will be chunks down to small texts and then transforms to a meaningful                        
                            data by model using Transformations..


        **Transformations do TWO things at the same time:**
                 They help generate human-like language
                 They create internal representations that have meaning to the model

                    > The human-readable text is just the surface result.
                    > The real intelligence lives inside the transformations.

       **Token limit:**
              Every LLM has a fixed “max token limit”
                     This is called the context window size.
                             If a model has 32k tokens:
                                   Prompt (input) = 20k tokens
                                   Answer (output) = 12k tokens
                                         > Works
                              But:
                                   Prompt = 30k
                                   Output = 5k
                                  Fails (exceeds limit)
                            





