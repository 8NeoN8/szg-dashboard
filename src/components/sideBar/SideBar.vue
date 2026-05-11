<template>
  <div class="side-bar">
    <InputGroup>
      <InputText id="tournament-search-input" v-model="searchString" class="side-bar-search" @change="search(searchString)" placeholder="Nombre de Torneo"/>
      <Button icon="pi pi-search" aria-label="Save" @click="search(searchString)"/>
    </InputGroup>
    
    <div class="tournament-search-result">
      
      <Listbox v-if="searchResult.length > 0" v-model="fodder" :options="searchResult" optionLabel="name" :pt="{listContainer: (options) => ({style: {'max-height':'17.5rem'}})}">
        <template #option="slotProps">
          <div class="" @click="tournamentSelection($event.target, slotProps.option)">
            {{ slotProps.option.name }} - {{ slotProps.option.id }}
            <br>
            {{ slotProps.option.date }}
          </div>
        </template>
      </Listbox>

    </div>

    <!-- <input type="text" v-model="setString" name="" id="" class="side-bar-search" v-if="selectedTournament" @input="tabOption == 'search' ? setFilter(setString) : setMod(setString)"> -->
    <InputGroup v-if="selectedTournament">
      <InputText id="set-search-input" v-model="setString" class="side-bar-search" @input="tabOption == 'search' ? setFilter(setString) : setMod(setString)"/>
      <Button icon="pi pi-search" aria-label="Search" @click="tabOption == 'search' ? setFilter(setString) : setMod(setString)"/>
    </InputGroup>

    <div class="set-search-result">
      <div class="skeleton-load" v-if="setResultLoading">
        <Skeleton class="ske" height="2rem"></Skeleton>
        <Skeleton class="ske" height="3rem"></Skeleton>
        <Skeleton class="ske" height="2rem"></Skeleton>
        <Skeleton class="ske" height="3rem"></Skeleton>
        <Skeleton class="ske" height="2rem"></Skeleton>
      </div>
      
      <Listbox v-if="setShow.length > 0" v-model="fodder" :options="setShow" optionLabel="name" class="list-box" :pt="{listContainer: (options) => ({style: {'max-height':'31rem'}})}">
        <template #option="slotProps">
          <div class="" @click="setSelection($event.target, slotProps.option)">
            {{ slotProps.option.pOne }} {{ slotProps.option.pOneScore}} - {{ slotProps.option.pTwoScore}} {{ slotProps.option.pTwo }}
          </div>
        </template>
      </Listbox>
    </div>

  </div>
</template>

<script>
export default {
  name: 'SideBar',
  data() {
    return {
      searchString: null,
      searchResult: [],
      selectedTournament: null,
      selectedTournamentItem: null,
      setString: null,
      setResult: [],
      setShow: [],
      selectedSet: null,
      selectedSetItem: null,
      setInfo: null,
      apiBaseUrl:'http://localhost:3000',
      players: [],
      fodder: null,
      setResultLoading: false
    }
  },
  props:{
    tabOption:{
      type: String,
      default: 'search'
    }
  },
  methods: {
    rngSize(width){
      if(width) return `${Math.ceil(Math.random() * 15)}rem`
      else return '2rem'
    },
    highlightItem(item,tournament = true){
      return
      item.classList.add('item-highlight')
      if(tournament && this.selectedTournamentItem){
        this.selectedTournamentItem.classList.remove('item-highlight')
      }else{
        if(this.selectedTournamentItem){
          this.selectedSetItem?.classList.remove('item-highlight')
        }
      }
    },
    tournamentSelection(element, tournament){
      this.setShow = []
      this.setResultLoading = true
      this.selectedTournament = tournament
      this.highlightItem(element)
      this.selectedTournamentItem = element
      this.poblateTournamentSetList(tournament)
    },
    setFilter(string){
      this.setShow = this.setResult.filter( set => set.pOne.toLowerCase().includes(string) || set.pOne.toLowerCase().includes(string))
    },
    setMod(string){

    },
    setSelection(element, set){
      this.selectedSet = set
      this.highlightItem(element, false)
      this.selectedSetItem = element
      //console.log(this.selectedSet);
      this.searchSet(set.id)
    },
    remakeSetGames(gArray, p1, p2){

      let games = []

      if(gArray[0].selections[0].entrant.participants[0].gamerTag != p1){
        for (let i = 0; i < gArray.length; i++) {
          
          let temp = Object.assign(gArray[i].selections[0])

          gArray[i].selections[0] = gArray[i].selections[1]

          gArray[i].selections[1] = temp
          
        }

      }

      for (let i = 0; i < gArray.length; i++) {
        
        let game = {
          order:gArray[i].orderNum,
          winner: this.checkMatchWinner(gArray[i]),
          p1: {
            name:gArray[i].selections[0].entrant.participants[0].gamerTag,
            character: gArray[i].selections[0].character.name
          },
          p2: {
            name:gArray[i].selections[1].entrant.participants[0].gamerTag,
            character: gArray[i].selections[1].character.name
          },
          stage: gArray[i].stage,
          winnerId: gArray[i].winnerId,
        }
        
        

        games.push(game)
      }

      return games
    },
    checkMatchWinner(match){
      if(match.winnerId == match.selections[0].entrant.id){
        return 'p1'
      }else return 'p2'
    },
    getCharactersFromGames(gArray, player){
      let chars = []

      for (let i = 0; i < gArray.length; i++) {
        chars.push(gArray[i].selections[player].character.name)
      }

      chars = [...new Set(chars)]

      return chars
    },
    async search(string){

      setTimeout(async () => {
        this.searchResult = []
        let reqUrl = `http://localhost:3000/startgg/tournament?searchName=${string}`
        let req = await fetch(reqUrl)
        
        if(req.ok){
          let res = await req.json()

          this.searchResult = res
        }else console.log('ERROOOOORRRRRRRR');

        console.log(this.searchResult);
      }, 250);

    },
    async poblateTournamentSetList(tournament){

      this.setResult = []

      for (let i = 0; i < tournament.events.length; i++) {
        let ev = tournament.events[i]
        let reqUrl = `http://localhost:3000/startgg/sets?id=${ev.id}`     
        let req = await fetch(reqUrl)
        
        if(req.ok){
          let res = await req.json()
          this.setResult.push(...res.event.sets.nodes)
        }else console.log('ERROOOOORRRRRRRR');
      }

      this.setResultLoading = false
      this.setShow = this.setResult
      console.log(this.setShow);
    },
    async searchSet(setId){
      let reqUrl = `http://localhost:3000/startgg/setInfo?id=${setId}` 

      let req = await fetch(reqUrl)
      
      if(req.ok){
        let res = await req.json()
        res = res.set

        let newSet = {
          id: res.id,
          p1: res.slots[0].standing.entrant.participants[0].gamerTag,
          p1Score: res.slots[0].standing.stats.score.value,
          p2: res.slots[1].standing.entrant.participants[0].gamerTag,
          p2Score: res.slots[1].standing.stats.score.value,
          games: this.remakeSetGames(res.games, res.slots[0].standing.entrant.participants[0].gamerTag, res.slots[1].standing.entrant.participants[0].gamerTag),
          p1Characters: this.getCharactersFromGames(res.games, 0),
          p2Characters: this.getCharactersFromGames(res.games, 1),
        }

        this.setInfo = newSet
        console.log(this.setInfo);
      }else console.log('ERROOOOORRRRRRRR');
    },
    async getPlayers(){

      let reqUrl = `${this.apiBaseUrl}/players`
      let req = await fetch(reqUrl)

      if(!req.ok){
        //! set a toast service to send errors to the user
        console.log('ERROR GETTING PLAYERS FROM API RETRYING IN 5 SECONDS...');
        setTimeout(() => {
          this.apiGetPlayers()
        }, 5000);
      }else{
        let res = await req.json()
        this.players = (Array.from(res.rows)).map(playerArray => {
          return {
            id: playerArray[0],
            name: playerArray[1].toUpperCase()
          }
        })
      }
    },
  },
  emits:['pickedSet']
}
</script>

<style>
@import './sideBar.css'
</style>