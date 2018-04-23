`[HttpGet]`
`[Route("team/{id}/competition/{competitionId}")]`
`public IActionResult GetTeamInFixture(Guid id, Guid competitionId)`
`{`
    `//Context.Fixtures.Add(new Fixture() { Id = Guid.NewGuid(), CreatedOn = DateTime.Today });`
    `//Context.SaveChanges();`

	`var fixtures = Context.Competitions`
		`.Include(a => a.Teams)`
		`.Include(a => a.Fixtures)`
		`.FirstOrDefault(b => b.Id == competitionId && b.Teams.Where(c => c.Id == id) != null)`
		`.Fixtures;`

    `return Ok(fixtures);`
`}`