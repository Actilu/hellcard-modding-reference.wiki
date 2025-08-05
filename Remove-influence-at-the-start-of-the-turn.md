I would probably do something like this:

``` as
void BeginExecute(BCCGInfluenceExecuteContext@ context, BCCGInfluenceInstanceBase@ influence)
{
    if(context.m_Turn != BCCGInfluenceTurn::BeginRound)
        return;
    
    influence.ForceRemove();
}
```